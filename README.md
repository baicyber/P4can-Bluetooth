# P4can-Bluetooth

> 用手机浏览器通过蓝牙控制 P4-CAN 板子的轻量控制台。

[中文](README.md) · [English](README.en.md) · [Français](README.fr.md)

本项目只开源**网页控制页面**与**实现原理**，不包含 P4-CAN 固件源码，也不包含运行在路由器上的网关后端源码。

```
手机浏览器 ──HTTP──> 网关（F50 / OpenWrt） ──BLE GATT──> P4-CAN 板子
```

页面本身是一个单文件 `index.html`，不依赖任何外部字体、JS 库或 CDN。它必须配合一个网关服务使用：网关负责扫描/连接 P4 的 BLE，把网页的请求转成 GATT 读写，再把设备的应答转成 HTTP 返回。

---

## 页面预览

以下截图为演示数据渲染，蓝牙地址与公网地址均已脱敏（`example.com` / `AA:BB:…`），不代表真实设备。

| 链路 · 概览 · 快捷控制 | 灯光 / 爆闪 · 功能开关 |
|---|---|
| ![链路、概览与快捷控制](assets/01-links.png) | ![灯光爆闪与功能开关](assets/02-lighting.png) |

| 板子 Wi‑Fi · 蓝牙 | OTA · 公网 · 日志 |
|---|---|
| ![Wi-Fi 与蓝牙控制](assets/03-radio.png) | ![OTA、公网访问与日志](assets/04-ota.png) |

---

## 页面功能

打开网关提供的地址，输入访问口令后即可看到：

- **链路**：扫描、连接、断开 P4-CAN，显示设备名、蓝牙地址、MTU。
- **概览**：固件版本、运行时长、CAN 状态、空闲堆。
- **快捷控制**：远光爆闪 / 后雾爆闪 / 氛围灯闪 / AP 强制远光 / 自动挂挡 / 立即停止。
- **灯光 / 爆闪**：远光与后雾的时长、动态刹车灯模式。
- **功能开关**：电池预热、门把手取消、AP 驾驶档、TL SSC 恢复（不支持的项会灰掉）。
- **板子 Wi‑Fi**：热点 SSID / IP、上游中继、射频开启 / 关闭（30 秒可撤销）、热点配置、中继配置、上电恢复、无连接休眠与等待时间。
- **板子蓝牙**：S3XY 蓝牙主机的总开关与自动回连，以及配对 / 连接数量。这里控制的是板子上的蓝牙按键主机，**不影响网关到 P4 的控制链路**。
- **固件升级**：选择 OTA 包上传刷写，带进度显示。

所有写操作都会立即回读状态刷新；状态类请求在页面可见时低频轮询。

---

## 原理

### 1. 为什么需要网关

P4-CAN 板子的 NimBLE 原本只做 **central**（用来连 S3XY 蓝牙按键 / TSL 模块），并没有对外提供可被手机连接的服务；而手机侧的 Web Bluetooth 在 iOS 上不可用。

因此方案是：在板子上增加一个 **BLE peripheral** 服务，与原有 central 角色共存（共用一套 NimBLE 主机，用引用计数隔离，互不影响）；再在一台始终在线、手机能访问的设备（F50 路由器）上跑网关，用 BlueZ 连上这个 peripheral，把 HTTP 请求桥接到 GATT。

这样手机端只需要普通浏览器，不需要 App，也不需要 Web Bluetooth。

### 2. GATT 服务

服务 UUID 前缀 `5043414e`（"PCAN"），包含五个特征：

| 特征 | UUID 前缀 | 方向 | 用途 |
|---|---|---|---|
| Service | `5043414e-0001-…` | — | 主服务 |
| CMD | `5043414e-0002-…` | 写 | 文本命令，空格分隔的 `k=v` |
| RSP | `5043414e-0003-…` | 通知 | 单行应答 `ok …` / `err <code> …` |
| OTA | `5043414e-0004-…` | 写 | `offset(u32 LE) + payload`，无响应 |
| INFO | `5043414e-0005-…` | 读 | `P4-CAN|版本|proto=1` |

基础命令（文本行）：

```
ping
who                     # 设备名、固件版本、协议版本、MTU、分片大小、API 能力
st                      # 运行状态
set perm=1 hs=1 fog=0 amb=1 ambp=5 ash=0
ota begin size=<n> crc=<hex>
ota status
ota abort
reboot
```

### 3. HTTP-over-BLE 隧道

板子固件本身带一个本机 WebServer（原本给 Wi‑Fi 面板用）。BLE 通道不重新实现这套接口语义，而是把 GATT 请求转发到板子自己的 `127.0.0.1` Web API，再把响应原样分帧回传。好处是固件以后新增接口，网关和页面都不用改。

请求：

```
api <id> <METHOD> <path> [<bodyLen>]   GET / 无 body 时直接执行
apib <id> <chunk>                     追加 body（可多次）
apie <id>                             强制提前执行
apic <id>                             放弃事务
```

应答：

```
j <id> <code> <len>
<len 字节原始 body，可能按 MTU 分片，可能是 UTF-8 中文>
j <id> end
```

失败时为 `err api <reason>`（busy / ota-active / bad-txn / begin / timeout）。

同一时刻只允许一个事务在飞：网关侧用锁串行调用，设备侧 15 秒没收到 `end` 会自动回收，避免一次断链把通道永久占住。**POST 参数放在 URL query 里，body 留空**，绕开 body 分片路径，链路更短也更稳。

### 4. OTA 通道

固件升级不走上面的 HTTP 隧道，而是走独立的 OTA 特征：

- 用**绝对偏移**而不是包序号：丢包时设备回 `err ota expect=<n>`，网关从 `n` 续传，不必整包重来。
- 设备侧用环形缓冲攒数据，攒够一定量再回一次进度通知，避免 RAM 被打爆。
- CRC32 由设备在写入时增量计算，`ota done` 前核对，不匹配就 `abort`，不会留下半包。
- 单帧 payload 上限 **480 B**：NimBLE 的写缓冲按 512 B mbuf 分配，4 字节帧头 + payload 一旦超过 512 会被整包**静默丢弃**（写入方不报错，设备也不回错误，只能靠进度停滞发现）。实测 480 B 正常、510 B 全丢。网关写入首包后会立即查 `ota status` 确认推进，没推进就自动减半。

### 5. 蓝牙与 Wi‑Fi 的关系（容易误解的点）

- 板子上 BLE peripheral 与 Wi‑Fi 共用同一颗无线协处理器，经 ESP-Hosted 只有一套 HCI。
- **开机时**：BLE 服务不会自己启动，要等 Wi‑Fi / AP 第一次成功起来后才允许初始化 BLE；否则共用主机还没就绪。
- **运行中**：这个闸门是一次性的——AP 起来过之后就一直开着。此时关闭 Wi‑Fi 不会自动停掉 BLE，所以关掉热点后蓝牙控制链路仍然是活的。
- 页面上的「板子蓝牙」开关控制的是 S3XY 按键主机，与控制链路不在同一条路径上。

### 6. 访问口令

网关可以把服务通过反向代理 / frp / Cloudflare Tunnel 暴露到公网。因为这条通道能刷固件、改车辆配置，所以 `/api/*` 默认要求口令：页面首次打开要求输入，之后记在浏览器本地；只有页面本身和存活探针是公开的。带口令的直链会在打开后把口令从地址栏抹掉，避免截图或分享时泄露。

---

## 目录结构

```
.
├── index.html       # 网页控制页面（单文件，无外部依赖）
├── README.md        # 本说明：原理与协议
├── README.en.md     # 英文说明
├── README.fr.md     # 法文说明
├── LICENSE          # MIT 许可证
├── assets/          # 页面预览截图
└── docs/sponsor/    # 赞助与联系二维码
```

## 范围说明

- **包含**：网页控制页面、原理与协议说明。
- **不包含**：P4-CAN 固件源码、网关后端源码、部署脚本、固件二进制。这些属于各自独立的部分，不在本仓库范围内。

页面要真正工作，需要满足两个外部条件：

1. 网关服务：在手机能访问、且蓝牙能连到 P4 的设备上运行，提供 `/api/state`、`/api/connect`、`/api/scan`、`/api/ota` 以及 `/b/api/*` 转发。
2. P4 固件：支持上面描述的 BLE peripheral 服务和 HTTP-over-BLE 隧道（`who` 应答里带 `api=1`）。

---

## ☕ 赞助

> 本项目免费开源。如果它确实帮到了你，欢迎赞助作者一些token，助力后续更新~

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_alipay.jpg" width="220" alt="支付宝收款码"><br><sub><b>支付宝</b></sub></td>
    <td align="center"><img src="docs/sponsor/wechat_reward_qr.jpg" width="220" alt="微信赞赏码"><br><sub><b>微信赞赏</b></sub></td>
  </tr>
</table>

## 📮 联系作者

> 问题反馈，更多项目。

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_douyin.jpg" width="220" alt="抖音二维码"><br><sub><b>抖音 · @耶基大学懂事长</b><br>抖音号 <code>yejiuni</code></sub></td>
    <td align="center"><img src="docs/sponsor/web_wechatauthor.jpg" width="220" alt="微信作者二维码"><br><sub><b>微信 · 扫码添加</b></sub></td>
  </tr>
</table>

---

[English](README.en.md) · [Français](README.fr.md)
