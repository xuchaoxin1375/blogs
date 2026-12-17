[toc]

> 本文回答三个问题：**我的 IP 是什么**(本机还是公网)、**这个 IP 在哪**(归属地 / ASN / 运营商)、**该选哪个工具或 API**。前半部分面向日常终端使用，后半部分面向开发接入，末尾附「不同服务查到不同 IP」的排查流程；商用选型放在附录，日常不必看。

## 结论先行(免费 + 日常够用)

- **终端查公网 IP**：`curl -s https://api.ipify.org`(纯 IP，适合脚本)；查中文归属地：`curl -s http://myip.ipip.net`、`curl -s cip.cc/<ip>`。
- **浏览器临时查**：[ip.sb](https://ip.sb/)、[ipinfo.io](https://ipinfo.io/)、[ifconfig.me](https://ifconfig.me/)；验证代理 / DNS 是否泄漏用 [ipleak.net](https://ipleak.net/)。
- **程序里免费查归属地**：本地离线库用 ip2region(国内)/ GeoLite2(全球)；在线免费接口用 ip-api.com(非商用、仅 HTTP)或 ipinfo。
- **结果不一致**：先排除 IPv4 / IPv6 差异，再确认代理是否真的生效，见下文[排查：为什么不同服务查到的 IP 不一样](#排查为什么不同服务查到的-ip-不一样)。

---

## 先分清：你要查的是哪个 IP

选工具之前先确认目标，否则很容易“查错对象”：

| 你要查的 | 实际是什么 | 用什么查 |
| --- | --- | --- |
| 本机 / 内网 IP | 网卡上配置的地址，常见于私有网段 | 系统命令(见下) |
| 公网出口 IP | 经 NAT(Network Address Translation，网络地址转换)、路由器、代理、CDN(Content Delivery Network，内容分发网络)之后，外部网站看到的源地址 | 回显服务、`curl`、网页工具(见[日常查询](#日常查询浏览器与终端)) |
| IP 归属地 / ASN(Autonomous System Number，自治系统号) | 某个公网 IP 的注册地、运营商、所属网络 | 免费 API(Application Programming Interface，应用程序接口)、离线库(见[免费 API 与离线库](#免费-api-与离线库开发接入)) |

常见私有 / 特殊地址段：`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、回环 `127.0.0.0/8`、链路本地 `169.254.0.0/16`；IPv6 为 `fc00::/7`(私有)和 `fe80::/10`(链路本地)。

查看本机地址：

```bash
# Windows(cmd / PowerShell 均可)
ipconfig

# PowerShell 结构化输出
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias,IPAddress

# Linux
ip addr          # 或 ip -4 addr
# macOS
ifconfig
```

> 关键点：本机 IP 与公网出口 IP 往往不同(中间隔着 NAT)；公网 IP 也可能因为代理、多出口或负载均衡而每次不同，这不一定是故障。

---

## 日常查询：浏览器与终端

### 浏览器站点(全部免费)

以下站点打开即可看到当前出口 IP 与基础归属信息：

| 站点 | 定位 |
| --- | --- |
| [ip.sb](https://ip.sb/) | IPv4/IPv6，简洁，附带基础归属信息 |
| [ipinfo.io](https://ipinfo.io/) | 字段清晰，开发者常用 |
| [ifconfig.me](https://ifconfig.me/) | 极简回显，也支持 curl |
| [ifconfig.co](https://ifconfig.co/) | 回显 IP，附带 UA(User-Agent，用户代理)、GeoLite2 信息 |
| [ipwho.is](https://ipwho.is/) | 返回详细 JSON(JavaScript Object Notation，JavaScript 对象表示法)数据 |
| [IP138](https://www.ip138.com/) | 中文归属地，兼手机号 / 邮编 / 身份证查询 |
| [CIP](https://www.cip.cc/) | 中文终端友好，提供 curl 用法 |
| [IPIP myip](https://www.ipip.net/myip.html) | 国内线路友好，显示 IP / 省市 / 运营商 |

**检测类**(验证代理是否真正生效)：

- [ipleak.net](https://ipleak.net/)：检测 IP、DNS(Domain Name System，域名系统)、WebRTC(Web Real-Time Communication，网页实时通信)等是否泄漏。
- [speed.do](http://speed.do/)：带 IP 信息与测速。

> 网页回显的是“该页面服务端看到的你”。若代理改写了 HTTP 头或存在透明代理，结果会随之变化。

### 终端 curl 用法

**只要公网 IP(纯文本，适合脚本)**

```bash
curl -s https://api.ipify.org      # 仅 IPv4
curl -s https://ifconfig.me/ip
curl -s https://ifconfig.co
curl -s https://ipinfo.io/ip
```

**中文输出 / 查归属地**

```bash
curl -s http://myip.ipip.net          # 当前 IP、国家/省市、运营商
curl -s cip.cc                        # 当前 IP 的归属地
curl -s cip.cc/8.8.8.8                # 指定 IP
curl -s "http://ip-api.com/json/8.8.8.8?lang=zh-CN" | jq   # 指定 IP，字段多
```

**详细 JSON 输出**

```bash
curl -s https://ipinfo.io/json
curl -s https://ipwho.is/
curl -s https://ipapi.is/
curl -s https://ipapi.co/country/     # 只取国家代码
curl -s https://ifconfig.co/json
```

**强制 IPv4 / IPv6**

```bash
curl -4 -s https://api.ipify.org      # 强制 IPv4
curl -6 -s https://api64.ipify.org    # 强制 IPv6(无 IPv6 出口会失败)
```

> `-4` 与 `-6` 结果不同是正常的：不少网络的 IPv4 与 IPv6 出口并非同一条线路。

### 封装成函数(bash / PowerShell)

```bash
# Bash / Zsh
myip() { curl -s http://myip.ipip.net; }

# 不带参数查当前出口，带参数查指定 IP
ipq() {
  if [ -z "$1" ]; then curl -s http://myip.ipip.net; else curl -s "cip.cc/$1"; fi
}
```

```powershell
# PowerShell(可写入 $PROFILE)
function myip { curl.exe -s http://myip.ipip.net }
function ipq([string]$ip) {
  if ($ip) { curl.exe -s "cip.cc/$ip" } else { curl.exe -s http://myip.ipip.net }
}
```

用法：`myip`、`ipq 8.8.8.8`。

两个常见坑：

- 不要写 `alias ipq='f(){ ... }; f'`，把函数定义塞进 alias 在多数 shell 中不可靠，直接用函数。
- PowerShell 里 `curl` 可能是 `Invoke-WebRequest` 的别名，脚本中要写 `curl.exe`；或用原生写法 `Invoke-RestMethod https://ipinfo.io/json`。

---

## 免费 API 与离线库(开发接入)

日常 / 小项目优先走免费路线：**能本地就本地(离线库)，要在线就选免 key 的接口**。

### 离线库(免费自建，推荐)

离线库部署在本地，不产生外部请求，适合后台查询与隐私敏感场景：

| 数据库 | 免费情况 | 推荐程度 |
| --- | --- | --- |
| **ip2region** | 开源，Apache-2.0，支持 IPv4/IPv6、多语言、XDB | **国内免费首选**，本地查询低延迟、隐私友好；注意内置数据更新频率不固定 |
| **MaxMind GeoLite2** | 免费数据库 + 免费 Web Service | 全球通用，生态成熟；城市级别不要过度相信 |
| **DB-IP Lite** | CSV/MMDB，每月更新，CC BY 4.0 | 免费离线全球库，必须 attribution；精度低于商业版 |
| **IP2Location LITE** | 注册后免费下载，含 IP2Location / IP2Proxy / ASN LITE | 需要位置与基础代理、VPN(Virtual Private Network，虚拟专用网)、Tor、ASN 的本地库方案 |
| **IPLocate Free Databases** | IP-to-Country、IP-to-ASN，CSV/MMDB，日更新，CC BY-SA 4.0 | 只需国家和 ASN 的高性能离线查询 |

### 免费在线 API 速查

在线接口适合无法落库或只需临时校验的场景，按免费额度与限制选择：

| 服务 | 免费额度 | 适合做什么 | 注意点 |
| --- | --- | --- | --- |
| **ip-api.com** | 免费、免 key；45 次/分钟/IP | 查指定 IP 的中文归属地，日常最省事 | 免费端点仅 HTTP、禁止商业使用 |
| **ipinfo.io** | 无账号公共 API 约 1,000/天；免费 Lite 官方说明 unlimited(需 token) | 国家、ASN、组织等轻量信息 | 免费 Lite 与旧接口字段不同，迁移需改 endpoint 与字段 |
| **ipify** | 免费、无认证、支持 HTTPS/CORS | 只查“我的公网 IP”，适合脚本 | 不提供地理位置，本质是 IP echo 服务 |
| **ipwho.is** | 免费、无需 key | 详细 JSON：位置、ASN、ISP(Internet Service Provider，互联网服务提供商)、时区、货币 | 适合备选 / 测试 |
| **GeoJS** | 官方称 “No rate limits yet”，支持 IPv4/IPv6、CORS(Cross-Origin Resource Sharing，跨域资源共享)、JSON/JSONP | 前端直接获取用户 IP 和简单 Geo 信息 | 数据来自 MaxMind GeoLite，适合轻量用途 |
| **ifconfig.co** | 免费网页 / API 风格工具 | 查公网 IP、User-Agent、GeoLite2 地理信息 | 偏“我是谁”，不是重型 IP 情报 API |
| **ipapi.co** | 30,000/月，1,000/天 | 城市、国家、ASN、组织、时区、货币 | 定位偏 free trial，生产看付费计划 |
| **ipgeolocation.io** | 1,000 credits/天，永久免费 | 位置、国家元数据、ASN 基础、时区 | 小项目够用，规模化需付费 |
| **IP2Location.io** | 50,000 次/月，需 attribution | 免费额度较高，带基础代理检测 | 免费字段较少，高级代理 / VPN 在付费层 |
| **DB-IP Free API** | 500 次/天 | 原型、小站点，查国家 / 省市 | 字段有限，更推荐本地 Lite 库 |
| **MaxMind GeoLite2** | Web Service 1,000 次/天；Country/City 库每天可多次下载 | 离线部署、日志分析、国家 / 城市级判断 | 免费版精度低于商业版，不应用于精确地址 / 住户识别 |

> 其他可选(新兴或额度较小，生产前自行验证准确率与稳定性)：Abstract IP Geolocation(1,000 次/月)、BigDataCloud(10k–50k/月)、FindIP(宣称无限)、IPWho(ipwho.org)、IPBot、IP-Atlas(2,000 次/月)、ipregistry(注册送 100,000 次)、ipdata.co(1,500 次/天，非商业)。

### 接入建议

- **缓存**：不要每个请求都实时查 IP。按 IP 或 `/24` 网段缓存 7–30 天；登录、风控、内容推荐短一些，普通访问统计长一些。
- **精度**：IP 归属地不是精确定位。移动网络、代理、VPN、CDN、企业出口、校园网都会偏移；移动网络的定位误差显著高于固定网络，且不同地区、不同数据库的失败率差异很大。
- **日常结论**：终端 / 个人用上文「终端 curl 用法」即可；项目里免费方案用 **ip2region 离线库 + ip-api.com 校验**(国内)、**GeoLite2 / DB-IP Lite**(全球)。

---

## 代理客户端里的回显接口

mihomo 等代理客户端的面板 / 规则测试常需要指定“回显地址”，以下均免费：

| 接口 | 特点 |
| --- | --- |
| `ipwho.is` | 详细 JSON |
| `ip.sb` | 简单 IP 信息 |
| `ipapi.is` | 详细 JSON，`curl -s https://ipapi.is/` |
| `ipapi.co` | 支持按字段取，如 `curl -s https://ipapi.co/country/` |

> 注意 `ipapi.is` 与 `ipapi.co` 是两个不同服务，不要混用域名。

---

## 排查：为什么不同服务查到的 IP 不一样

核心结论：**你看到的“当前 IP”不一定是同一条网络路径的出口 IP**。即使在 PowerShell 里设置了 `$env:http_proxy` / `$env:https_proxy`，不同服务仍可能返回不同 IP。通常先怀疑代理软件的分流规则(国内站点可能自动直连)，其次才是客户端差异。

按可能性从高到低依次排查：

1. **确认命令与代理是否生效**

   ```powershell
   Get-Command curl          # 是不是 Invoke-WebRequest 别名
   Get-Command curl.exe
   curl.exe -v https://api.ipify.org
   ```

   输出里若出现下面内容，说明走了代理：

   ```shell
   Uses proxy env variable https_proxy == ...
   Trying 127.0.0.1:7890...
   CONNECT api.ipify.org:443 HTTP/1.1
   ```

   再强制对比代理与直连：

   ```powershell
   curl.exe --proxy http://127.0.0.1:7890 https://api.ipify.org   # 强制走代理
   curl.exe --noproxy "*" https://api.ipify.org                    # 强制不走代理
   ```

   两者不同，说明代理确实生效；两者相同，说明请求根本没走代理，应检查规则或变量。

2. **检查 HTTP / HTTPS 代理变量写法**

   ```powershell
   $env:https_proxy="https://127.0.0.1:7890"   # 常见错误
   $env:https_proxy="http://127.0.0.1:7890"    # 本地端口通常是 HTTP 代理
   ```

   `https_proxy` 表示“访问 HTTPS 目标时用哪个代理”，不代表“代理连接本身使用 HTTPS”。

3. **排除 IPv4 / IPv6 差异(最常见原因之一)**

   ```powershell
   curl.exe -4 https://api.ipify.org
   curl.exe -6 https://api64.ipify.org
   ```

   有的服务优先返回 IPv4，有的支持 IPv6，有的按连接类型返回。`-4` 与 `-6` 结果不同属正常。

4. **代理本身有多个出口节点**

   常见情况：

   - 同一节点背后有多个出口 IP；
   - IPv4 与 IPv6 出口不同；
   - 不同域名走了不同规则；
   - 负载均衡导致每次连接出口不同；
   - 两个回显域名被分流到不同节点。

   规则模式、分流、负载均衡、自动选择节点时都会出现。

5. **`NO_PROXY` / `no_proxy` 绕过了代理**

   ```powershell
   Get-ChildItem Env:*proxy*
   Remove-Item Env:NO_PROXY -ErrorAction SilentlyContinue
   Remove-Item Env:no_proxy -ErrorAction SilentlyContinue
   ```

   其中包含的域名、通配规则或网段会让部分请求直连。

6. **不同服务识别的是不同层面的 IP**

   可能展示：TCP 连接源 IP、CDN 边缘看到的 IP、`X-Forwarded-For` 头、Cloudflare / Fastly / Akamai 后的判断结果、IPv4-mapped 或 IPv6 地址、NAT 网关 / 云厂商暴露的地址。用多个极简服务交叉对比更可靠：

   ```powershell
   curl.exe https://api.ipify.org
   curl.exe https://ifconfig.me/ip
   curl.exe https://icanhazip.com
   curl.exe https://checkip.amazonaws.com
   ```

### 现象与最可能原因

结合上面的排查结果，可按现象直接定位：

| 现象 | 最可能原因 |
| --- | --- |
| 国内站与国外站查到不同 IP | 代理分流：国内直连、国外走代理 |
| 同一个命令每次结果不同 | 节点多出口 / 负载均衡 |
| `-4` 与 `-6` 不同 | IPv4/IPv6 出口不同 |
| 网页与 `curl` 不同 | 浏览器走系统代理 / 扩展代理，`curl` 未读到变量或反之 |
| 强制 `--proxy` 后仍与预期不符 | 代理端口协议写错，或该端口并非代理 |
| 全部命令都一致，仅某一服务不同 | 该服务识别的是 CDN / X-Forwarded-For 层地址 |

### 一条龙排查命令

```powershell
Get-Command curl
Get-Command curl.exe
curl.exe -v https://api.ipify.org
curl.exe --proxy http://127.0.0.1:7890 https://api.ipify.org
curl.exe --noproxy "*" https://api.ipify.org
curl.exe -4 --proxy http://127.0.0.1:7890 https://api.ipify.org
curl.exe -6 --proxy http://127.0.0.1:7890 https://api64.ipify.org
```

如果强制代理时结果仍然不同，大概率是：**代理节点多出口、IPv4/IPv6 出口不同，或代理规则 / 负载均衡导致不同服务走了不同出口**。

---

## 日常使用注意

- **隐私**：回显类服务能看到你的公网 IP、User-Agent 与请求头；不要把内部地址、密钥等敏感信息拼进第三方查询 URL(Uniform Resource Locator，统一资源定位符)。
- **免费额度**：ip-api.com 免费版仅 HTTP 且禁商用、45 次/分钟；IPIP 免费接口每天 50 次；在线接口都别高频调用，按上文[接入建议](#接入建议)做缓存。
- **精度预期**：归属地通常只到城市级，移动网络、代理、CDN 会偏移，不可用于精确定位。
- **HTTPS**：有安全要求时优先选支持 HTTPS 的接口(ipify、ipinfo、ipwho.is、ipapi.is 等)。

---

## 附录：进阶参考(商用 / 国内地图 IP 定位)

> 以下为商用或生产环境选型内容，日常查询用不到，需要接正式业务时再看。

### 国内商用 / 半免费方案

| 方案 | 定位 | 关键限制 / 注意 |
| --- | --- | --- |
| **IPIP.NET** | 专业 IP 库厂商：BGP(Border Gateway Protocol，边界网关协议)/ASN、全球监测点、24 小时准实时更新；有区县库、高精度定位、IPv6 库、代理风险识别 | 免费接口仅 IPv4、每天 50 次，只够测试；适合正式业务、风控、日志归属地统计 |
| **百度地图普通 IP 定位** | 返回省市 + 经纬度，支持 IPv4/IPv6，城市级、坐标约城市中心 | 不适合“精确定位某个人”；适合初始化城市、天气城市、表单省市预填 |
| **高德地图 IP 定位** | 普通版接口简单(HTTP GET，JSON/XML) | 普通版仅 IPv4、不解析国外 IP；IPv6 / 海外 / 高精度需高级版商务咨询 |
| **腾讯位置服务 IP 定位** | 常见接口 `ws/location/v1/ip` | 接入前以控制台实际额度、并发、协议为准 |
| **PConline IP 接口** | whois 页公开多个接口(`ip.jsp`、`ipJson.jsp`、`ipAreaCoordJson.jsp` 等)，可传 IP、设精度 | 仅适合手工查询 / 临时脚本 / 对照测试；SLA(Service Level Agreement，服务等级协议)、限流、商用授权不清晰 |
| **纯真 CZ88** | 国内历史较长的离线库，工具生态多 | 官方免费 API 文档不清晰，多为第三方封装；商用前确认授权 |

**怎么选**：面向用户的页面展示(“用户来自哪个城市”)用百度 / 高德普通 IP 定位最省事；做风控、画像、日志归属地统计则用 IPIP.NET 商业数据 + 本地缓存 + 百度 / 高德 / 腾讯兜底。
