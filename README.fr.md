# P4can-Bluetooth

> Une console légère pour contrôler une carte P4-CAN via Bluetooth depuis un navigateur mobile.

[中文](README.md) · [English](README.en.md) · **Français**

Ce projet ne publie que la **page de contrôle web** et les **principes de fonctionnement**. Il ne contient ni le code source du firmware P4-CAN, ni le code source du backend de la passerelle exécuté sur le routeur.

```
Navigateur mobile ──HTTP──> Passerelle (F50 / OpenWrt) ──BLE GATT──> Carte P4-CAN
```

La page est un fichier unique `index.html`, sans polices externes, bibliothèques JS ni CDN. Elle doit être utilisée avec un service de passerelle : celle-ci recherche et connecte le P4 en BLE, traduit les requêtes web en lectures/écritures GATT, puis convertit les réponses de l'appareil en réponses HTTP.

---

## Aperçu de la page

Les captures ci-dessous sont générées avec des données de démonstration ; les adresses Bluetooth et publiques sont masquées (`example.com` / `AA:BB:…`) et ne correspondent à aucun appareil réel.

| Lien · Vue d'ensemble · Commandes rapides | Éclairage / strobe · Options |
|---|---|
| ![Lien, vue d'ensemble et commandes rapides](assets/01-links.png) | ![Éclairage strobe et options](assets/02-lighting.png) |

| Wi-Fi de la carte · Bluetooth | OTA · Accès public · Journaux |
|---|---|
| ![Contrôles Wi-Fi et Bluetooth](assets/03-radio.png) | ![OTA, accès public et journaux](assets/04-ota.png) |

---

## Fonctionnalités de la page

Ouvrez l'adresse fournie par la passerelle et saisissez le jeton d'accès :

- **Lien** : rechercher, connecter et déconnecter le P4-CAN ; affiche le nom de l'appareil, son adresse Bluetooth et le MTU.
- **Vue d'ensemble** : version du firmware, temps de fonctionnement, état du CAN, mémoire heap libre.
- **Commandes rapides** : strobe des feux de route / strobe du feu antibrouillard arrière / clignotement de l'éclairage d'ambiance / feux de route forcés en mode AP / passage automatique des rapports / arrêt immédiat.
- **Éclairage / strobe** : durées des feux de route et du feu antibrouillard arrière, mode de feux de freinage dynamiques.
- **Options** : préchauffage de la batterie, désactivation des poignées de porte, profil de conduite AP, restauration TL SSC (les éléments non pris en charge sont grisés).
- **Wi-Fi de la carte** : SSID / IP du point d'accès, répéteur en amont, activation / désactivation de la radio (annulable pendant 30 secondes), configuration du point d'accès et du répéteur, réactivation au démarrage, veille en l'absence de connexion et délai associé.
- **Bluetooth de la carte** : interrupteur général et reconnexion automatique de l'hôte Bluetooth S3XY, ainsi que les nombres d'appareils appariés / connectés. Cet interrupteur agit sur l'hôte des boutons de la carte, **pas** sur la liaison de contrôle entre la passerelle et le P4.
- **Mise à jour du firmware** : sélectionner un paquet OTA, le téléverser et le flasher, avec suivi de la progression.

Toutes les opérations d'écriture relisent immédiatement l'état et actualisent l'affichage ; les requêtes d'état sont interrogées à basse fréquence lorsque la page est visible.

---

## Principe

### 1. Pourquoi une passerelle est nécessaire

La pile NimBLE de la carte P4-CAN agissait à l'origine uniquement comme **central** (pour connecter les boutons Bluetooth S3XY / modules TSL) et n'exposait aucun service peripheral auquel un téléphone puisse se connecter ; or Web Bluetooth n'est pas disponible sur iOS.

La solution consiste à ajouter un service **BLE peripheral** sur la carte, qui coexiste avec le rôle central existant (partageant un seul hôte NimBLE, isolé par comptage de références pour que les deux ne s'interfèrent pas), et à exécuter une passerelle sur un appareil toujours allumé et accessible depuis le téléphone (routeur F50). Celle-ci se connecte au peripheral via BlueZ et fait le pont entre les requêtes HTTP et GATT.

Le téléphone n'a alors besoin que d'un navigateur ordinaire : aucune application, aucun Web Bluetooth.

### 2. Service GATT

Préfixe de l'UUID du service `5043414e` (« PCAN »), avec cinq caractéristiques :

| Caractéristique | Préfixe UUID | Direction | Rôle |
|---|---|---|---|
| Service | `5043414e-0001-…` | — | Service principal |
| CMD | `5043414e-0002-…` | Écriture | Commandes texte, paires `k=v` séparées par des espaces |
| RSP | `5043414e-0003-…` | Notification | Réponses sur une ligne `ok …` / `err <code> …` |
| OTA | `5043414e-0004-…` | Écriture | `offset(u32 LE) + payload`, sans réponse |
| INFO | `5043414e-0005-…` | Lecture | `P4-CAN|version|proto=1` |

Commandes de base (lignes de texte) :

```
ping
who                     # nom de l'appareil, version du firmware, version du protocole, MTU, taille des fragments, capacité API
st                      # état de fonctionnement
set perm=1 hs=1 fog=0 amb=1 ambp=5 ash=0
ota begin size=<n> crc=<hex>
ota status
ota abort
reboot
```

### 3. Tunnel HTTP-over-BLE

Le firmware de la carte exécute déjà un WebServer local (à l'origine pour le panneau Wi-Fi). Plutôt que de réimplémenter la sémantique de ces API, le canal BLE transmet les requêtes GATT à la propre Web API de la carte sur `127.0.0.1` et renvoie la réponse telle quelle, sous forme de trames. Avantage : les nouveaux points d'API du firmware ne nécessitent aucune modification de la passerelle ni de la page.

Requête :

```
api <id> <METHOD> <path> [<bodyLen>]   exécuté directement pour GET / sans corps
apib <id> <chunk>                     ajouter le corps (répétable)
apie <id>                             forcer l'exécution anticipée
apic <id>                             abandonner la transaction
```

Réponse :

```
j <id> <code> <len>
<len octets de corps brut, éventuellement fragmentés selon le MTU, éventuellement en UTF-8 chinois>
j <id> end
```

En cas d'échec : `err api <reason>` (busy / ota-active / bad-txn / begin / timeout).

Une seule transaction à la fois est autorisée : la passerelle sérialise les appels avec un verrou, et l'appareil récupère automatiquement une transaction qui n'a pas reçu `end` dans les 15 secondes, afin qu'une simple déconnexion ne bloque pas définitivement le canal. **Les paramètres POST sont placés dans la query de l'URL, avec un corps vide**, ce qui évite le chemin de fragmentation du corps et rend la liaison plus courte et plus fiable.

### 4. Canal OTA

Les mises à jour du firmware n'utilisent pas le tunnel HTTP ci-dessus, mais la caractéristique OTA dédiée :

- **Offsets absolus** au lieu de numéros de paquets : en cas de perte, l'appareil répond `err ota expect=<n>` et la passerelle reprend depuis `n` sans recommencer toute l'image.
- L'appareil accumule les données dans un tampon circulaire et n'envoie une notification de progression qu'après une certaine quantité, afin de ne pas épuiser la RAM.
- Le CRC32 est calculé incrémentalement pendant l'écriture et vérifié avant `ota done` ; un écart déclenche `abort`, sans laisser d'image partielle.
- La limite d'une trame est de **480 octets** : NimBLE alloue les tampons d'écriture avec des mbufs de 512 octets, et un en-tête de 4 octets plus de 512 octets de charge est **silencieusement ignoré** (l'émetteur ne reçoit aucune erreur et l'appareil n'envoie rien non plus — seul un blocage de la progression le révèle). Mesure : 480 octets fonctionnent, 510 octets sont tous perdus. La passerelle vérifie `ota status` juste après la première trame et divise la taille par deux si la progression ne avance pas.

### 5. Bluetooth et Wi-Fi (point souvent mal compris)

- Sur la carte, le peripheral BLE et le Wi-Fi partagent le même coprocesseur sans fil, avec une seule interface HCI via ESP-Hosted.
- **Au démarrage** : le service BLE ne démarre pas seul ; il ne peut s'initialiser qu'après le premier démarrage réussi du Wi-Fi / AP, sinon l'hôte partagé n'est pas prêt.
- **En fonctionnement** : ce verrou est unique — une fois l'AP activé, il reste ouvert. Désactiver le Wi-Fi à ce moment-là n'arrête pas le BLE : la liaison de contrôle Bluetooth reste active après la désactivation du point d'accès.
- L'interrupteur « Bluetooth de la carte » de la page agit sur l'hôte des boutons S3XY, qui suit un chemin différent de la liaison de contrôle.

### 6. Jeton d'accès

La passerelle peut exposer le service sur Internet via un proxy inverse / frp / Cloudflare Tunnel. Comme ce canal permet de flasher le firmware et de modifier les réglages du véhicule, `/api/*` exige un jeton par défaut : la page le demande à la première ouverture et le conserve localement dans le navigateur ; seules la page elle-même et la sonde de santé sont publiques. Un lien direct contenant le jeton l'efface de la barre d'adresse après ouverture, pour éviter qu'une capture ou un partage ne le divulgue.

---

## Structure du dépôt

```
.
├── index.html       # Page de contrôle web (fichier unique, aucune dépendance externe)
├── README.md        # Documentation en chinois
├── README.en.md     # Documentation en anglais
├── README.fr.md     # Documentation en français
├── LICENSE          # Licence MIT
├── assets/          # Captures d'aperçu
└── docs/sponsor/    # Codes QR pour le soutien et le contact
```

## Périmètre

- **Inclus** : page de contrôle web, principes et documentation du protocole.
- **Exclus** : code source du firmware P4-CAN, code source du backend de passerelle, scripts de déploiement, binaires de firmware. Ces éléments appartiennent à d'autres parties et sont hors du périmètre de ce dépôt.

Pour que la page fonctionne réellement, deux conditions externes doivent être réunies :

1. Un service de passerelle : exécuté sur un appareil accessible depuis le téléphone et capable de se connecter au P4 en Bluetooth, fournissant `/api/state`, `/api/connect`, `/api/scan`, `/api/ota` et le relais `/b/api/*`.
2. Le firmware P4 : prenant en charge le service BLE peripheral et le tunnel HTTP-over-BLE décrits ci-dessus (`who` contient `api=1`).

---

## ☕ Soutenir

> Le projet est gratuit et open source. S'il vous a été utile, vous pouvez offrir quelques tokens à l'auteur pour soutenir les prochaines mises à jour~

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_alipay.jpg" width="220" alt="QR code Alipay"><br><sub><b>Alipay</b></sub></td>
    <td align="center"><img src="docs/sponsor/wechat_reward_qr.jpg" width="220" alt="QR code WeChat Reward"><br><sub><b>Récompense WeChat</b></sub></td>
  </tr>
</table>

## 📮 Contacter l'auteur

> Rapports de problèmes et autres projets.

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_douyin.jpg" width="220" alt="QR code Douyin"><br><sub><b>Douyin · @耶基大学懂事长</b><br>ID <code>yejiuni</code></sub></td>
    <td align="center"><img src="docs/sponsor/web_wechatauthor.jpg" width="220" alt="QR code WeChat de l'auteur"><br><sub><b>WeChat · scannez pour ajouter</b></sub></td>
  </tr>
</table>

---

[中文](README.md) · [English](README.en.md)
