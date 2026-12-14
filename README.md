# Hi there, I'm MickeyZZC 👋

**运维开发工程师 | Ops/DevOps Engineer** — China · [Blog](https://blog.mickeyzzc.top/) · [Mi&amp;Bee Studio](https://www.mickeyzzc.top)

---

## 中文

一名从运维走向开发的运维开发工程师，中文网名**蓝宝石的傻话**，热衷于**可观测性（Observability）**与**云原生**技术，同时是一名嵌入式与 IoT 爱好者。创建了 [Mi&amp;Bee Studio](https://github.com/Mi-Bee-Studio)，专注自托管、隐私可控的软件与硬件产品。**MiBee** 之名取自我英文网名 **Mickeyzzc** 的 *Mi*，与我爱人网名 **Bee** 的组合。

- 🛠 **技术栈**：Golang / Rust / Python / Shell / Lua / C；ESP32、STM32 等嵌入式开发
- 📊 **监控平台**：基于 Prometheus / Thanos / VictoriaMetrics 搭建过支持日千亿指标量的跨地域混合云监控平台，持有 4 项专利
- 🌱 **开源贡献**：[Thanos](https://github.com/thanos-io/thanos/pull/6267)、[kube-state-metrics](https://github.com/kubernetes/kube-state-metrics/pull/2217)；曾用 Rust 为 [DeepFlow](https://github.com/deepflowys/deepflow) 实现 MongoDB 协议解码，并受邀做现场分享
- 📝 **更多介绍**：见[关于我](https://blog.mickeyzzc.top/about.html)

### 代表项目

| 项目 | 简介 |
| --- | --- |
| [MiBeeNvr](https://github.com/Mi-Bee-Studio/MiBeeNvr) ⭐ | 轻量自托管 NVR，单二进制零依赖，RTSP/ONVIF/GB28181 接入，WebRTC/HLS 播放，可在低功耗 ARM 设备运行 |
| [security-collector-exporter](https://github.com/mickeyzzc/security-collector-exporter) | 面向 Prometheus 的 Linux 安全信息采集器，已在某金融企业内部落地，解决等保项目监控问题 |
| [MiBeeSteward](https://github.com/Mi-Bee-Studio/MiBeeSteward) | 设备管理与监控系统，SNMP/ICMP/HTTP 探测、网络扫描，单二进制部署 |
| [releases](https://github.com/mickeyzzc/releases) | 发布会：闭源产品的公开二进制发布中心（MiBeeBell / MiBeeReach / MiBeeVision：归档、SHA-256 校验与使用指南） |
| [stream-metrics-route](https://github.com/mickeyzzc/stream-metrics-route) | 高性能指标路由网关，双 Hashmod 调度，支持 Remote Write / Kafka / 熔断；已在某企业内部落地，支撑亿级高维数据的流计算处理 |
| [onvif-go](https://github.com/mickeyzzc/onvif-go) | ONVIF 客户端 + 虚拟相机服务，零第三方依赖，兼容海康/Axis/大华等设备 |
| [onvif-rs](https://github.com/mickeyzzc/onvif-rs) | ONVIF 设备端（服务端）Rust 库：Device/Media/Imaging/PTZ SOAP 服务、WS-Discovery 应答、WS-Security 鉴权；字节稳定响应，专为 NVR 对接适配 |
| [gb28181-go](https://github.com/mickeyzzc/gb28181-go) | GB/T 28181-2016/2022 Go 库：设备端（UAC）与平台（UAS）双角色，SIP 信令、MANSCDP XML、RTP/PS 媒体与回放 |
| [gb28181-rs](https://github.com/mickeyzzc/gb28181-rs) | GB/T 28181-2016/2022 Rust 设备端（UAC）库：SIP 信令、MANSCDP XML、RTP/PS 推流与回放 |
| [onvif-c](https://github.com/mickeyzzc/onvif-c) | 面向 ESP-IDF 的纯 C ONVIF 设备端库：SOAP / WS-Discovery / Pull-Point 事件，零第三方依赖、约 10 KB 代码占用，脱胎于 MiBee Cam 固件，响应 XML 与 MiBee NVR 字节级一致 |
| [hugo-themes-zhi](https://github.com/mickeyzzc/hugo-themes-zhi) | 极简 Hugo 博客主题：明暗模式、MathJax、Mermaid，纯 Hugo Pipes 零构建工具 |
| [serialtap](https://github.com/mickeyzzc/serialtap) | 即插即抓的 USB 串口中间件（Go 单二进制，Linux / Windows / macOS）：热插拔捕获、错误事件流、esptool 编排、Web 面板，面向 ESP32 设备群调试 |
| [wfp-device-sdk](https://github.com/mickeyzzc/wfp-device-sdk) | homepulse 家庭 IoT 平台的板端 SDK：可移植 C99 WFP 协议栈 + blackbox（ESP32 网络探测终端，Prometheus 兼容） |
| [incus-fleet](https://github.com/mickeyzzc/incus-fleet) | 多 Incus 集群自托管控制面：单 UI/API 管理多集群，实例跨集群一键复制/迁移（含有状态虚拟机热迁移） |
| [esp32 系列](https://github.com/orgs/Mi-Bee-Studio/repositories?q=esp32) | 多款 ESP32 摄像头固件：MJPEG 推流、移动侦测、OTA、Web 配置 |
| [MiBee Eye 相机家族](https://github.com/xiqing85/mibee-eye-rs) | 把任意 Linux 板子/PC 变成 ONVIF/GB28181 摄像机：Rust/Go 双实现 + PC 采集端 + 统一 WebUI（xiqing85 账号维护） |

## English

An Ops/DevOps engineer who grew from operations into development (known online in Chinese communities as **蓝宝石的傻话**). Passionate about **observability** and **cloud-native** technologies, and an embedded/IoT tinkerer. Founder of [Mi&amp;Bee Studio](https://github.com/Mi-Bee-Studio), focused on self-hosted, privacy-first software and hardware. The name **MiBee** combines the *Mi* from my handle **Mickeyzzc** with my wife's handle, **Bee**.

- 🛠 **Tech stack**: Golang / Rust / Python / Shell / Lua / C; embedded dev on ESP32, STM32, etc.
- 📊 **Monitoring**: Built a cross-region hybrid-cloud monitoring platform handling billions of metrics per day with Prometheus / Thanos / VictoriaMetrics; holder of 4 patents
- 🌱 **Open source**: Contributor to [Thanos](https://github.com/thanos-io/thanos/pull/6267) and [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics/pull/2217); implemented MongoDB protocol decoding in Rust for [DeepFlow](https://github.com/deepflowys/deepflow)'s agent and gave an invited talk about it
- 📝 **More**: see [About me](https://blog.mickeyzzc.top/about.html)

### Featured projects

| Project | About |
| --- | --- |
| [MiBeeNvr](https://github.com/Mi-Bee-Studio/MiBeeNvr) ⭐ | Lightweight self-hosted NVR — single static binary, zero deps; RTSP/ONVIF/GB28181 ingest, WebRTC/HLS playback, runs on low-power ARM |
| [security-collector-exporter](https://github.com/mickeyzzc/security-collector-exporter) | Linux security information collector for Prometheus; deployed inside a financial enterprise for compliance (等保) monitoring |
| [MiBeeSteward](https://github.com/Mi-Bee-Studio/MiBeeSteward) | Device management & monitoring: SNMP/ICMP/HTTP probing, network scanning, single-binary deploy |
| [releases](https://github.com/mickeyzzc/releases) | Public binary-release hub for the closed-source products (MiBeeBell / MiBeeReach / MiBeeVision): archives, SHA-256 checksums, feature guides |
| [stream-metrics-route](https://github.com/mickeyzzc/stream-metrics-route) | High-performance metrics routing gateway with Remote Write / Kafka support; deployed in production to handle streaming computation of billions of high-dimensional metrics |
| [onvif-go](https://github.com/mickeyzzc/onvif-go) | ONVIF client + virtual camera server in Go, zero third-party deps |
| [onvif-rs](https://github.com/mickeyzzc/onvif-rs) | ONVIF Device (server) library in Rust — SOAP Device/Media/Imaging/PTZ, WS-Discovery responder, WS-Security auth; byte-stable responses for NVR interop |
| [gb28181-go](https://github.com/mickeyzzc/gb28181-go) | GB/T 28181-2016/2022 libraries for Go — device (UAC) and platform (UAS) roles: SIP signaling, MANSCDP XML, RTP/PS media, playback |
| [gb28181-rs](https://github.com/mickeyzzc/gb28181-rs) | GB/T 28181-2016/2022 device-side (UAC) library for Rust — SIP signaling, MANSCDP XML, RTP/PS media push, playback |
| [onvif-c](https://github.com/mickeyzzc/onvif-c) | ONVIF Device (server) library for ESP-IDF in plain C — SOAP / WS-Discovery / Pull-Point events, zero third-party deps, ~10 KB footprint; extracted from the MiBee Cam firmware, byte-stable against MiBee NVR |
| [hugo-themes-zhi](https://github.com/mickeyzzc/hugo-themes-zhi) | Minimal Hugo blog theme built with pure Hugo Pipes |
| [serialtap](https://github.com/mickeyzzc/serialtap) | Zero-touch USB serial middleware (single Go binary, Linux / Windows / macOS) — hot-plug capture, error-event stream, esptool orchestration, web panel; built for ESP32 fleet debugging |
| [wfp-device-sdk](https://github.com/mickeyzzc/wfp-device-sdk) | Board-side SDK of the homepulse home-IoT platform — portable C99 WFP protocol stack + blackbox (ESP32 network probing terminal, Prometheus-compatible) |
| [incus-fleet](https://github.com/mickeyzzc/incus-fleet) | Self-hosted control plane for multiple independent Incus clusters — one UI/API, one-click instance copy/move across clusters incl. live migration of stateful VMs |
| [ESP32 series](https://github.com/orgs/Mi-Bee-Studio/repositories?q=esp32) | ESP32 camera firmwares: MJPEG streaming, motion detection, OTA, web config |
| [MiBee Eye camera family](https://github.com/xiqing85/mibee-eye-rs) | Turn any Linux board or PC into an ONVIF/GB28181 camera: Rust & Go implementations, PC capture agent, unified WebUI (maintained under xiqing85) |

---

### 公众号 / WeChat Official Account

微信搜索「**蓝宝石的傻话**」或扫码关注，推送网络、可观测性与 IoT 实战笔记。
Search **蓝宝石的傻话** in WeChat, or scan the QR code below.

<p align="center">
  <img src="assets/wechat-mp.png" alt="微信公众号：蓝宝石的傻话" width="450">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white" alt="ESP32">
</p>
