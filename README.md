# Actual Budget for TerraMaster TOS 7 (`actual-outkastm`)

**Actual** is a super-fast, privacy-focused, local-first personal finance and envelope budgeting app built with Node.js and SQLite — featuring optional end-to-end encrypted multi-device sync, transaction rules, schedules, custom reports, and bank import/sync — packaged for TerraMaster OS 7 (TOS 7) NAS systems by **OutkastM**.

---

## Overview & Key Features

- **Envelope / Zero-Based Budgeting:** Track income, categories, rollovers, goals, schedules, and multi-account reconciliations in real time.
- **Local-First & End-to-End Encrypted Sync:** Budget data runs locally in the browser and syncs to your self-hosted Actual server on your NAS with optional end-to-end encryption.
- **Imports, Rules & Reports:** Import CSV, QIF, OFX, QFX, CAMT.053, or YNAB4/nYNAB files, automate categorization with flexible rules, and inspect net-worth and cash-flow reports.
- **Optional Bank Sync & OIDC:** Optional automatic bank synchronization (SimpleFIN, GoCardless, Pluggy) and OpenID Connect (OIDC) login when configured by the user.

## First-Time Setup & Login

1. Open **TOS App Center** and install **Actual** (`actual-outkastm`).
2. Launch Actual from the TOS 7 desktop or navigate to `http://NAS_IP:3275` (or via an HTTPS reverse proxy pointing to port `3275`).
3. **Important — HTTPS Requirement (`SharedArrayBuffer`):** Actual's web client requires a browser secure context (`HTTPS` or `localhost`) to use `SharedArrayBuffer`. When accessing from another device on your LAN, connect through an HTTPS reverse proxy (e.g., TOS 7 / Nginx / Caddy / Tailscale HTTPS) or configure `ACTUAL_HTTPS_KEY` and `ACTUAL_HTTPS_CERT` inside `/data`.
4. **Initial Server Password:** No default password is pre-configured — on first launch you will be prompted to create your server password and initialize your first budget file.

## Port, Storage & Permissions

- **WebUI URL:** `http://NAS_IP:3275` (Host port `3275` -> Container port `5006`, HTTP; place behind HTTPS reverse proxy for LAN access)
- **Container Image:** `actualbudget/actual-server:26.12.0` (multi-arch `linux/amd64` & `linux/arm64`)
- **Persistent Data Mount:** `/data` -> `/data:rw` (SQLite server database, synced budget files, and optional TLS certs stored under the app's TOS 7 `DockerAppData` directory)
- **Container User:** Runs as unprivileged user `1000:1000` (`PUID=1000`, `PGID=1000`). Ensure the host `/data` directory grants read/write permissions to UID/GID `1000:1000`.

---

# Privacy Policy & Open-Source License Notice

## Part 1: Privacy Policy

### 1. Package Maintainer & Build Disclaimer
This TOS 7 Docker Compose package (`actual-outkastm`) is assembled and maintained by **OutkastM** (`https://tmnascommunity.eu`) using the official upstream multi-arch Docker image `actualbudget/actual-server:26.12.0` published by the **Actual Budget** project. The maintainer does not modify the upstream container image, does not operate any backend servers for Actual, and does not collect, receive, or have access to any user data.

### 2. Local Data Processing
Actual runs locally on your TerraMaster NAS. All budget files, accounts, transactions, sync state, and optional encrypted snapshots remain exclusively on your NAS inside `/data` and your local browser storage.

### 3. Third-Party APIs & Network Data Flow

| Endpoint / Interface | Direction | Purpose | Required? |
| --- | --- | --- | --- |
| `http://NAS_IP:3275` (Container port `5006`) | Local LAN Inbound | Actual web interface, encrypted budget sync API, and local health checks | Required (Local only) |
| SimpleFIN / GoCardless / Pluggy Bank Sync APIs | Outbound HTTPS | Optional automated bank transaction import when explicitly configured by the user | Optional (Opt-in) |
| Configured OIDC Identity Provider | Outbound HTTPS | Optional single sign-on authentication when enabled by the administrator | Optional (Opt-in) |

No advertising SDKs, third-party analytics, or maintainer telemetry are included.

### 4. Data Retention & Deletion
All budget files and server databases reside solely on your NAS storage under `/data`. You may export or delete budgets inside Actual at any time, or permanently remove all data by uninstalling the package and deleting its `DockerAppData` directory.

### 5. Security Measures
- Runs strictly as unprivileged non-root user `1000:1000` without `privileged` mode or `host` networking.
- Supports optional client-side end-to-end encryption so synced budget files stored on disk are encrypted before leaving the browser.
- Persistent storage is isolated inside the mounted `/data` volume.

## Part 2: Upstream Open-Source Software License

Actual Budget is free and open-source software licensed under the **MIT License**.

- **Copyright:** Copyright James Long and Actual Budget contributors
- **License Text:** <https://github.com/actualbudget/actual/blob/master/LICENSE.txt>
- **Source Code:** <https://github.com/actualbudget/actual>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files, to deal in the Software without restriction, subject to the conditions of the MIT License. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.

## Part 3: Contact & Support

- **Community Page & Downloads (OutkastM):** <https://tmnascommunity.eu/download/actual-docker>
- **Official Website & Docs:** <https://actualbudget.org/>
- **Upstream Project & Issue Tracker:** <https://github.com/actualbudget/actual>

---

# 隐私政策与开源软件许可声明（中文版）

## 第一部分：隐私政策

### 1. 打包维护者与免责声明
本 TOS 7 Docker Compose 安装包（`actual-outkastm`）由社区维护者 **OutkastM**（`https://tmnascommunity.eu`）基于 **Actual Budget** 官方团队发布的多架构镜像 `actualbudget/actual-server:26.12.0` 打包维护。维护者未修改上游容器镜像，不运营任何后台服务器，也不会收集、接收或访问您的任何数据。

### 2. 本地数据处理
Actual 完全运行在您的铁威马 TerraMaster NAS 本地环境中。所有预算账本、账户记录、交易流水、同步状态及可选端到端加密数据均仅存储在您本地 NAS 的 `/data` 挂载目录与浏览器本地存储中。

### 3. 第三方接口与网络数据流向

| 接口 / 地址 | 方向 | 用途 | 是否必需 |
| --- | --- | --- | --- |
| `http://NAS_IP:3275`（容器端口 `5006`） | 局域网本地入站 | 本地 Actual 网页界面、账本同步 API 与容器健康检查 | 必需（仅本地） |
| SimpleFIN / GoCardless / Pluggy 银行同步接口 | 出站 HTTPS | 仅在用户主动启用并配置银行自动同步后连接 | 可选（需手动开启） |
| 管理员配置的 OIDC 身份认证服务 | 出站 HTTPS | 仅在管理员主动配置 OIDC 登录时连接 | 可选（需手动开启） |

本应用不包含任何广告 SDK、第三方统计分析或维护者遥测组件。

### 4. 数据保留与删除
所有预算与同步数据均完全保存在您 NAS 的 `/data` 目录中。您可随时在 Actual 内导出或删除账本，或通过卸载应用并清理其 `DockerAppData` 目录来彻底删除全部数据。

### 5. 安全措施
- 容器严格以非 root 用户 `1000:1000` 运行，不启用 `privileged` 特权模式，不使用 `host` 网络模式。
- 支持客户端端到端加密，确保同步到 NAS 磁盘的预算数据在离开浏览器前即已加密。
- 持久化数据隔离在 `/data` 挂载卷中。

## 第二部分：上游开源软件许可

Actual Budget 为自由开源软件，采用 **MIT 许可证（MIT License）** 发布。

- **版权归属：** Copyright James Long 及 Actual Budget 贡献者
- **完整许可证文本：** <https://github.com/actualbudget/actual/blob/master/LICENSE.txt>
- **上游源代码仓库：** <https://github.com/actualbudget/actual>

本软件按“原样”提供，不附带任何明示或暗示的担保，详情请参阅 MIT License 协议条款。

## 第三部分：联系与支持

- **社区下载与支持页面（OutkastM）：** <https://tmnascommunity.eu/download/actual-docker>
- **官方网站与文档：** <https://actualbudget.org/>
- **上游项目与问题反馈：** <https://github.com/actualbudget/actual>
