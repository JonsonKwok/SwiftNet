<div align="center">

# ⚡ SwiftNet 迅维 — 轻量级企业网络设备运维监控平台

**开箱即用的网络设备监控、自动拓扑、终端端口定位、零登录路径追踪与配置运维一体化系统**

[🌐 官方网站](https://swiftnet.gsytld.com/) · [🚀 在线演示（免密直达）](https://swiftnet.gsytld.com/demo/) · [📦 下载中心](https://swiftnet.gsytld.com/download.html) · [📖 English README](./README_EN.md)

![Version](https://img.shields.io/badge/Release-v0.2.0-2563eb?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-0ea5e9?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-%E7%BA%AF%E6%9C%AC%E5%9C%B0%E7%A6%BB%E7%BA%BF-10b981?style=flat-square)
![License](https://img.shields.io/badge/License-Proprietary-64748b?style=flat-square)

</div>

---

> **说明**：本仓库为 **SwiftNet 迅维** 的官方版本发布、使用文档与问题反馈仓库（**不含源码**）。请直接前往本仓库 [Releases](../../releases) 或 [官网下载中心](https://swiftnet.gsytld.com/download.html) 免费下载离线安装包。

---

## ✨ 为什么选择 SwiftNet 迅维？

传统开源监控（如 Zabbix / Cacti）搭环境、找 MIB 模板、手画拓扑动辄折腾一两周；商业网管又动辄数万元且强绑定外网。**SwiftNet 迅维** 专为一线网络工程师与企业机房打造——**解压即用、纯本地离线运行、一个界面管全网**：

| 对比维度 | 传统监控（Zabbix 等） | SwiftNet 迅维 |
| :--- | :--- | :--- |
| **部署难度** | 需配置 DB / Web / Agent / 模板，耗时数天 | **Windows 双击即启 / Linux 一键脚本**，无需 Docker 与外网 |
| **多品牌识别** | 手动找 MIB、导入适配模板 | 自动识别华为、华三、思科、锐捷、山石等主流数通设备 |
| **网络拓扑** | 手动维护或插件拼装 | **LLDP 双向自动发现互联链路**，带实时流量动效 |
| **终端定位** | 需逐台登交换机查 ARP + MAC 表 | **输入 IP / MAC 秒级定位到接入交换机与物理端口** |
| **故障排障** | 登录沿途多台设备查路由与策略 | **零登录路径追踪**：串联二三层路由 + 防火墙策略判定 |
| **日常运维** | 仅监控告警 | 内置 **Web 多标签 SSH 终端（含录屏审计）、配置自动备份比对、机柜 U 位、光模块、无线 AC/AP、IPAM** |

---

## 🚀 在线体验（免密直达）

无需安装，点击直接体验完整功能（采用脱敏数据 24 小时循环回放，只读体验）：

👉 **[https://swiftnet.gsytld.com/demo/](https://swiftnet.gsytld.com/demo/)**

---

## 📸 实机界面预览

### 1. 运行总览 & Top 接口流量
一屏掌握纳管设备在线率、活动告警、今日 Trap 与实时 Top 接口吞吐。

![运行总览](./assets/01-dashboard.png)

### 2. LLDP 自动网络拓扑
自动发现全网交换机、防火墙、无线 AC 互联关系，支持分层排版、双向链路校验与实时流量动效。

![网络拓扑](./assets/02-topology.png)

### 3. 终端秒级定位（IP / MAC → 交换机物理端口）
输入任意终端 IP 或 MAC，自动串联 ARP 与 FDB 转发表，直接定位到接入交换机、物理端口与端口终端列表。

![终端定位](./assets/06-locate.png)

### 4. 无线 AC / AP 管理与白名单监控
支持无线控制器统一纳管、在线 AP / 终端趋势曲线、SSID 分布以及白名单备注与未上线时长统计。

![无线管理](./assets/05-wireless.png)

### 5. 机柜 U 位可视化管理
多机房、多排机柜直观展示设备 U 位占用、空间利用率与异常状态，支持资产台账导出。

![机柜管理](./assets/03-racks.png)

---

## 🧩 核心功能一览

- **多品牌统一监控**：支持 **华为、华三（H3C）、思科（Cisco）、锐捷、山石防火墙** 等主流厂商，自动采集设备型号、CPU/内存、温度、接口速率/错包丢包与光模块品牌/型号/收发光功率。
- **自动发现与全网拓扑**：网段自动扫描纳管（带历史记录），基于 LLDP/CDP 自动绘制交互式拓扑图。
- **终端定位 & MAC 地址表**：IP/MAC 一键查接入交换机端口，支持按设备/VLAN 检索与 Excel 导出。
- **访问路径追踪**：输入源 IP → 目的 IP + 协议端口，自动推演逐跳路由与防火墙安全策略放行/阻断结论。
- **无线 AC / AP 管理**：监控 AP 负载、客户端在线趋势、弱信号终端与白名单备注/离线时长。
- **运维工具箱**：多标签 Web SSH 终端（支持危险命令拦截与操作录屏回放）、设备配置定时备份与行级差异比对、机柜 U 位管理、IPAM 子网地址管理、专线 ICMP 丢包抖动监控、实时告警与多渠道通知、端口流量大屏与运维大屏。

---

## 📦 免费下载与快速启动（v0.2.0）

从本仓库 **[Releases 页面](../../releases)** 或 **[官网下载中心](https://swiftnet.gsytld.com/download.html)** 下载对应离线包（内含空库，无历史脏数据）：

| 平台 | 文件名 | 大小 | SHA256 |
| :--- | :--- | :---: | :--- |
| **Windows 64 位**（绿色免安装） | `SwiftNet-v0.2.0-win64.zip` | 28.97 MB | `ef1f482b3ae3199f75783e5cde9ae46ec5328c1f04988520280c5d9b667f7dfd` |
| **Linux x86_64**（离线部署版） | `SwiftNet-v0.2.0-linux-x64.tar.gz` | 48.94 MB | `ffc62f189395b496edc2b0bbfe396facf641a20bdfa52097c42179ba024e22b8` |

### Windows 快速启动
1. 解压 `SwiftNet-v0.2.0-win64.zip` 到任意纯英文路径（如 `D:\SwiftNet`）。
2. 双击 **`启动SwiftNet.bat`** 即可在后台启动服务（同时附带 `停止SwiftNet.bat` 与 `重启SwiftNet.bat`）。
3. 浏览器打开 `http://127.0.0.1:8010/`。
4. 默认管理员账号：`admin` / 初始密码：`admin@123`（首次登录建议修改密码）。

### Linux 快速启动
```bash
tar -xzf SwiftNet-v0.2.0-linux-x64.tar.gz
cd SwiftNet-v0.2.0-linux-x64
./start.sh        # 后台启动（日志位于 logs/swiftnet.log）
./status.sh       # 查看运行状态
./stop.sh         # 停止服务
./restart.sh      # 重启服务
```
启动后访问 `http://<服务器IP>:8010/`，默认账号 `admin` / `admin@123`。

---

## 💬 问题反馈 & 新设备型号适配

遇到 Bug、功能建议，或希望新增某品牌/型号交换机、防火墙、光模块或无线 AC 的 SNMP 适配，欢迎直接在本仓库提交 **[Issues](../../issues)**：
- 反馈新设备适配时，建议提供设备厂商、型号及对应 MIB / OID 信息（注意先对真实 IP/团体字脱敏）。
- 商业授权与离线激活码说明请访问官方网站：[https://swiftnet.gsytld.com/buy.html](https://swiftnet.gsytld.com/buy.html)

---

## 📄 许可协议

SwiftNet 迅维为闭源商业软件，本仓库仅用于二进制安装包发布、文档展示与社区问题反馈。详情请参阅 [LICENSE](./LICENSE)。

---

## ⭐ Star History

<a href="https://www.star-history.com/#JonsonKwok/SwiftNet&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=JonsonKwok/SwiftNet&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=JonsonKwok/SwiftNet&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=JonsonKwok/SwiftNet&type=Date" />
 </picture>
</a>
