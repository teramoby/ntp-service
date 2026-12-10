# Teramoby Time (`ntp.teramoby.com`)

> **Your time server doesn't work everywhere.** We automatically route you to the best one—wherever you are.

<p align="center">
  <a href="#english">English</a> · <a href="#中文">中文</a> · <a href="https://time.teramoby.com">Website</a> · <a href="https://groups.google.com/g/teramoby-time">Google Groups</a>
</p>

---

<a id="english"></a>

## Overview

**`ntp.teramoby.com`** is a **100% free** global geo-routed public NTP (Network Time Protocol) endpoint operated by [Teramoby](https://time.teramoby.com).

Configure a single hostname once across servers, desktops, routers, and IoT fleets worldwide. Geographic DNS (Geo-DNS) automatically steers each device to a nearby, low-latency authoritative public NTP cluster—with **zero proxy hop**, **no account**, and **no API key**.

| Specification | Value |
| :--- | :--- |
| **NTP Hostname** | `ntp.teramoby.com` |
| **Website & Live Telemetry** | https://time.teramoby.com |
| **Protocols** | NTPv4 / SNTP |
| **Port** | UDP `123` |
| **IP Connectivity** | Dual-Stack IPv4 & IPv6 |
| **Pricing** | 100% Free Forever (no account or registration) |

### Why `ntp.teramoby.com`?

- **One Hostname, Works Everywhere**: Many public time servers work great in one region but time out, suffer heavy jitter, or become unreachable across international borders (for example, between Mainland China and overseas networks). `ntp.teramoby.com` solves this at the DNS layer.
- **Zero Proxy Hop**: Routing happens strictly via Geo-DNS. Every UDP `123` time-sync packet travels directly between your device and the selected regional authoritative public NTP cluster—never proxied or relayed.
- **Battle-Tested Infrastructure (10+ Years)**: Built on a geo-routed public NTP infrastructure operating continuously in production for over a decade, serving **600M+ monthly DNS address lookups** (billions to tens of billions of actual NTP syncs per month) across **270+ global cities**.
- **Global & Mainland China Coverage**:
  - **Worldwide (Americas / Europe / APAC / Africa)**: Steered to globally distributed Anycast public NTP edge infrastructure for fast, nearby synchronization.
  - **Mainland China**: Steered to domestic low-latency authoritative public NTP clusters for direct, low-jitter synchronization.

### Quick Setup

#### Linux (`chrony`)
```bash
# /etc/chrony/chrony.conf
server ntp.teramoby.com iburst

sudo systemctl restart chrony
chronyc tracking
```

#### Linux (`systemd-timesyncd`)
```ini
# /etc/systemd/timesyncd.conf
[Time]
NTP=ntp.teramoby.com
```
```bash
sudo systemctl restart systemd-timesyncd
timedatectl timesync-status
```

#### macOS
- **GUI**: **Apple Menu → System Settings → General → Date & Time** → enable *Set time and date automatically* → click **Set…** next to *Source* → enter `ntp.teramoby.com` → **OK**.
- **Terminal**:
```bash
sudo systemsetup -setnetworktimeserver ntp.teramoby.com
sudo systemsetup -setusingnetworktime on
```

#### Windows
- **GUI**: Press `Win + R` → run `timedate.cpl` → **Internet Time** tab → **Change settings…** → check *Synchronize with an Internet time server* → enter `ntp.teramoby.com` → **Update now** → **OK**.
- **PowerShell (Administrator)**:
```powershell
w32tm /config /manualpeerlist:"ntp.teramoby.com" /syncfromflags:manual /reliable:YES /update
w32tm /resync
w32tm /query /status
```

#### Routers / Embedded / IoT
Set the NTP server address to **`ntp.teramoby.com`** over **UDP port `123`** (Dual-Stack IPv4 & IPv6 supported).

### Quick Verification

```bash
# macOS / Linux (sntp)
sntp ntp.teramoby.com

# Linux (chrony)
chronyc sources -v
```

### Contribute & Contact

Help us make `ntp.teramoby.com` even better worldwide! If the NTP cluster routed to your region or ISP has high latency, jitter, or sync issues, please share your city/country, ISP, and a quick `sntp ntp.teramoby.com` or `chronyc tracking` output so we can optimize routing rules for your area:

- **Community Mailing List (Google Groups)**: https://groups.google.com/g/teramoby-time
- **GitHub Issues**: [Open an issue](https://github.com/teramoby/ntp-service/issues)
- **Direct Email (Spam-Protected)**: Reveal at https://time.teramoby.com/#contact

### Acknowledgements

Special thanks to upstream public time infrastructure providers such as **AWS** and **Cloudflare** for providing reliable, free global time synchronization services.

---

<a id="中文"></a>

## 简介

**`ntp.teramoby.com`** 是由 [Teramoby](https://time.teramoby.com) 运营的**永久免费**全球智能路由公共 NTP（网络时间协议）授时入口。

无论你的服务器、个人电脑、路由器还是物联网设备身处世界何处，只需统一配置一个域名 `ntp.teramoby.com`。系统会通过地理智能 DNS（Geo-DNS）自动将请求调度至当地稳定、低延迟的权威公共 NTP 集群——**零代理中转、无需注册、永久免费**。

| 参数 | 说明 |
| :--- | :--- |
| **NTP 服务器地址** | `ntp.teramoby.com` |
| **官方网站与实时数据** | https://time.teramoby.com |
| **支持协议** | NTPv4 / SNTP |
| **端口** | UDP `123` |
| **网络协议栈** | IPv4 / IPv6 双栈 |
| **费用** | 永久免费（免账号、免 API Key） |

### 核心特点

- **一个地址，全球通畅**：单一公共 NTP 服务器往往在部分地区可用性不佳、跨国抖动大甚至超时。`ntp.teramoby.com` 在 DNS 层按地理位置自动选择最优集群，一套配置即可通用于海内外。
- **纯 DNS 调度，零中转延迟**：调度仅发生在域名解析阶段，所有 UDP `123` 校时数据包均由终端设备直连目标权威公共 NTP 集群，不经过任何代理或中转节点。
- **十余年生产级验证**：底层全球智能路由授时基础设施已在生产环境持续稳定运行十余年，月度权威 DNS 地址解析量超过 **6 亿次**（实际全球 NTP 校时请求达数十亿至数百亿次），覆盖全球 **270+ 城市边缘节点**。
- **中国内地与海外分流优化**：
  - **全球海外地区（美洲 / 欧洲 / 亚太 / 非洲等）**：自动调度至全球分布式 Anycast 公共授时边缘网络，就近响应。
  - **中国内地**：自动调度至中国内地低延迟权威公共 NTP 集群，直连低抖动。

### 快速配置

#### Linux（`chrony`）
```bash
# /etc/chrony/chrony.conf
server ntp.teramoby.com iburst

sudo systemctl restart chrony
chronyc tracking
```

#### Linux（`systemd-timesyncd`）
```ini
# /etc/systemd/timesyncd.conf
[Time]
NTP=ntp.teramoby.com
```
```bash
sudo systemctl restart systemd-timesyncd
timedatectl timesync-status
```

#### macOS
- **图形界面**：点击左上角 ** 苹果菜单 → 系统设置 → 通用 → 日期与时间** → 开启「自动设置时间和日期」→ 点击来源右侧的 **设置…** → 填入 `ntp.teramoby.com` → 点击 **好**。
- **终端命令**：
```bash
sudo systemsetup -setnetworktimeserver ntp.teramoby.com
sudo systemsetup -setusingnetworktime on
```

#### Windows
- **图形界面**：按 `Win + R` 运行 `timedate.cpl` → 切换到 **Internet 时间** 选项卡 → 点击 **更改设置…** → 勾选「与 Internet 时间服务器同步」→ 服务器填入 `ntp.teramoby.com` → 点击 **立即更新** → **确定**。
- **管理员 PowerShell**：
```powershell
w32tm /config /manualpeerlist:"ntp.teramoby.com" /syncfromflags:manual /reliable:YES /update
w32tm /resync
w32tm /query /status
```

#### 路由器 / 嵌入式 / IoT 设备
将 NTP 服务器地址设为 **`ntp.teramoby.com`**，端口 **UDP `123`**（同时支持 IPv4 与 IPv6）。

### 快速验证

```bash
# macOS / Linux
sntp ntp.teramoby.com

# Linux (chrony)
chronyc sources -v
```

### 共建与反馈

欢迎全球开发者与用户一起改进 `ntp.teramoby.com` 的区域路由体验！如果你发现当前为你分配的 NTP 集群在所在地区或运营商下延迟偏高、抖动较大或同步异常，欢迎附带你的国家/城市、运营商名称以及一次 `sntp ntp.teramoby.com` 或 `chronyc tracking` 的测试结果联系我们：

- **社区邮件列表（Google Groups）**：https://groups.google.com/g/teramoby-time
- **GitHub Issues**：[提交反馈](https://github.com/teramoby/ntp-service/issues)
- **直接邮件（防爬虫保护）**：前往 https://time.teramoby.com/#contact 点击查看联系邮箱

### 致谢

感谢 **AWS**、**Cloudflare** 等上游公共授时基础设施提供商长期为全球互联网提供稳定、免费的时间同步服务。
