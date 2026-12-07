# P4can-Bluetooth

> A lightweight console for controlling a P4-CAN board over Bluetooth from a phone browser.

[中文](README.md) · **English** · [Français](README.fr.md)

This project open-sources only the **web control page** and the **technical principles**. It does not include the P4-CAN firmware source code, nor the gateway backend source code running on the router.

```
Phone browser ──HTTP──> Gateway (F50 / OpenWrt) ──BLE GATT──> P4-CAN board
```

The page is a single `index.html` file with no external fonts, JS libraries, or CDN dependencies. It must be paired with a gateway service: the gateway scans for and connects to the P4 over BLE, translates web requests into GATT reads/writes, and maps the device's replies back to HTTP responses.

---

## Page preview

The screenshots below are rendered with demo data; Bluetooth and public addresses are redacted (`example.com` / `AA:BB:…`) and do not represent real devices.

| Link · Overview · Quick controls | Lighting / strobe · Feature toggles |
|---|---|
| ![Link, overview and quick controls](assets/01-links.png) | ![Strobe lighting and feature toggles](assets/02-lighting.png) |

| Board Wi-Fi · Bluetooth | OTA · Public access · Logs |
|---|---|
| ![Wi-Fi and Bluetooth controls](assets/03-radio.png) | ![OTA, public access and logs](assets/04-ota.png) |

---

## Page features

Open the address provided by the gateway and enter the access token to see:

- **Link**: scan, connect, and disconnect the P4-CAN; shows device name, Bluetooth address, and MTU.
- **Overview**: firmware version, uptime, CAN status, free heap.
- **Quick controls**: high-beam strobe / rear-fog strobe / ambient-light flash / forced high beam in AP mode / automatic gear engagement / immediate stop.
- **Lighting / strobe**: high-beam and rear-fog durations, dynamic brake-light mode.
- **Feature toggles**: battery preheating, door-handle cancel, AP driving profile, TL SSC restore (unsupported items are greyed out).
- **Board Wi-Fi**: hotspot SSID / IP, upstream repeater, radio on/off (undoable within 30 seconds), hotspot configuration, repeater configuration, restore on boot, sleep when idle and sleep delay.
- **Board Bluetooth**: master switch and auto-reconnect for the S3XY Bluetooth host, plus paired / connected counts. This controls the button host on the board, **not** the gateway-to-P4 control link.
- **Firmware upgrade**: pick an OTA package, upload and flash it, with a progress indicator.

All write operations immediately read the state back and refresh; status requests are polled at a low frequency while the page is visible.

---

## How it works

### 1. Why a gateway is needed

The P4-CAN board's NimBLE stack originally acted only as a **central** (to connect S3XY Bluetooth buttons / TSL modules) and exposed no peripheral service a phone could connect to; meanwhile Web Bluetooth is unavailable on iOS.

The solution is to add a **BLE peripheral** service on the board that coexists with the existing central role (sharing one NimBLE host, isolated with reference counting so neither affects the other), and to run a gateway on an always-on device the phone can reach (an F50 router). The gateway connects to that peripheral via BlueZ and bridges HTTP requests to GATT.

The phone then only needs a regular browser — no app, no Web Bluetooth.

### 2. GATT service

Service UUID prefix `5043414e` ("PCAN"), with five characteristics:

| Characteristic | UUID prefix | Direction | Purpose |
|---|---|---|---|
| Service | `5043414e-0001-…` | — | Primary service |
| CMD | `5043414e-0002-…` | Write | Text commands, space-separated `k=v` pairs |
| RSP | `5043414e-0003-…` | Notify | Single-line replies `ok …` / `err <code> …` |
| OTA | `5043414e-0004-…` | Write | `offset(u32 LE) + payload`, no response |
| INFO | `5043414e-0005-…` | Read | `P4-CAN|version|proto=1` |

Basic commands (text lines):

```
ping
who                     # device name, firmware version, protocol version, MTU, chunk size, API capability
st                      # running status
set perm=1 hs=1 fog=0 amb=1 ambp=5 ash=0
ota begin size=<n> crc=<hex>
ota status
ota abort
reboot
```

### 3. HTTP-over-BLE tunnel

The board firmware already runs a local WebServer (originally for the Wi-Fi panel). Instead of reimplementing those API semantics, the BLE channel forwards GATT requests to the board's own `127.0.0.1` Web API and frames the response back verbatim. The benefit: new firmware endpoints need no changes to the gateway or the page.

Request:

```
api <id> <METHOD> <path> [<bodyLen>]   executed directly for GET / no body
apib <id> <chunk>                     append body (can be repeated)
apie <id>                             force early execution
apic <id>                             abort the transaction
```

Response:

```
j <id> <code> <len>
<len bytes of raw body, possibly fragmented by MTU, possibly UTF-8 Chinese>
j <id> end
```

On failure: `err api <reason>` (busy / ota-active / bad-txn / begin / timeout).

Only one transaction is allowed in flight at a time: the gateway serialises calls with a lock, and the device auto-reclaims a transaction that has not seen `end` within 15 seconds, so a single disconnect cannot permanently block the channel. **POST parameters go in the URL query with an empty body**, avoiding the body-fragmentation path and keeping the link shorter and more robust.

### 4. OTA channel

Firmware upgrades do not use the HTTP tunnel above; they use the dedicated OTA characteristic:

- **Absolute offsets** instead of packet sequence numbers: on packet loss the device replies `err ota expect=<n>` and the gateway resumes from `n` instead of restarting the whole image.
- The device accumulates data in a ring buffer and sends a progress notification only after a certain amount, so RAM is not exhausted.
- CRC32 is computed incrementally while writing and checked before `ota done`; a mismatch triggers `abort`, leaving no partial image.
- Single-frame payload cap is **480 B**: NimBLE allocates write buffers with 512-byte mbufs, and a 4-byte frame header plus anything over 512 is **silently dropped** (the writer gets no error and the device sends no error — only a stalled progress detects it). Measured: 480 B works, 510 B all lost. The gateway checks `ota status` right after the first frame to confirm progress, and halves the chunk size if it did not advance.

### 5. Bluetooth vs Wi-Fi (a common misunderstanding)

- On the board, the BLE peripheral and Wi-Fi share the same wireless coprocessor, with a single HCI via ESP-Hosted.
- **At boot**: the BLE service does not start on its own; it is allowed to initialise only after Wi-Fi / AP has successfully started once, otherwise the shared host is not ready.
- **At runtime**: that gate is one-shot — once the AP has come up, it stays open. Turning Wi-Fi off at that point does not stop BLE, so the Bluetooth control link remains alive after the hotspot is disabled.
- The "Board Bluetooth" switch on the page controls the S3XY button host, which is a different path from the control link.

### 6. Access token

The gateway can expose the service on the public internet through a reverse proxy / frp / Cloudflare Tunnel. Because that channel can flash firmware and change vehicle settings, `/api/*` requires a token by default: the page asks for it on first open and stores it locally in the browser; only the page itself and the health probe are public. A token-bearing direct link clears the token from the address bar after opening it, so screenshots or shares do not leak it.

---

## Repository layout

```
.
├── index.html       # Web control page (single file, no external dependencies)
├── README.md        # Documentation in Chinese
├── README.en.md     # Documentation in English
├── README.fr.md     # Documentation in French
├── LICENSE          # MIT license
├── assets/          # Preview screenshots
└── docs/sponsor/    # Sponsor and contact QR codes
```

## Scope

- **Included**: web control page, principles and protocol documentation.
- **Not included**: P4-CAN firmware source, gateway backend source, deployment scripts, firmware binaries. These belong to separate parts and are outside this repository.

For the page to actually work, two external conditions must be met:

1. A gateway service: running on a device the phone can reach and that can connect to the P4 over Bluetooth, providing `/api/state`, `/api/connect`, `/api/scan`, `/api/ota` and `/b/api/*` forwarding.
2. P4 firmware: supporting the BLE peripheral service and HTTP-over-BLE tunnel described above (`who` response contains `api=1`).

---

## ☕ Support

> The project is free and open source. If it saved you time, feel free to buy the author a coffee.

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_alipay.jpg" width="220" alt="Alipay"><br><sub><b>Alipay</b></sub></td>
    <td align="center"><img src="docs/sponsor/wechat_reward_qr.jpg" width="220" alt="WeChat Reward"><br><sub><b>WeChat Reward</b></sub></td>
  </tr>
</table>

## 📮 Contact

> Bug reports, and more projects.

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_douyin.jpg" width="220" alt="Douyin QR"><br><sub><b>Douyin · @耶基大学懂事长</b><br>ID <code>yejiuni</code></sub></td>
    <td align="center"><img src="docs/sponsor/web_wechatauthor.jpg" width="220" alt="WeChat QR"><br><sub><b>WeChat · scan to add</b></sub></td>
  </tr>
</table>

---

[中文](README.md) · [Français](README.fr.md)
