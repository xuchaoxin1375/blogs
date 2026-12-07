[toc]

> 针对某一次 Webshare 共享代理套餐的 API 排查与异常现象记录。

## 结论摘要

- 402 `bandwidthlimit` **不是 250 GB 流量用尽**：排查时套餐仅用 11.31 MiB / 2605 次请求，代理批量返回 402 后恢复。
- 100 个代理能正常访问普通 HTTPS 站点，但访问 `learn.chatgpt.com` 会在 TLS 阶段被重置；同一代理用“Vercel IP + Host 头”能拿到与本地 VPN 完全一致的页面，说明是目标站按 SNI/出口 IP 拦截，不是带宽或密码问题。
- API 显示套餐 `active`、`shared/default`、250 GB、100 个代理；代理全部 `valid=true`，但 `is_proxy_used=true`。
- `stats/aggregate` 对不同 `plan_id` 返回相同数据，实际是账号级汇总，不能用来区分套餐。
- 账号在排查前已有 2605 次请求 / 11.31 MiB，其中 83% 走美国代理；如果这不是本人操作，需要检查账号是否被他人使用。

## API 认证与只读端点

Webshare 管理 API 使用 API key，不是代理名单下载 token：

- 认证头：`Authorization: Token <API_KEY>`
- 只读端点：
  - `GET /api/v2/subscription/`：订阅、当前 plan、起止日期、续费状态
  - `GET /api/v2/subscription/plan/<PLAN_ID>/`：套餐状态、带宽上限、代理数量、类型
  - `GET /api/v3/proxy/list/status?plan_id=<PLAN_ID>`：名单状态、用户名、`is_proxy_used`
  - `GET /api/v2/stats/aggregate/?plan_id=<PLAN_ID>`：流量、请求数、失败原因、最后请求时间
  - `GET /api/v2/proxy/list/?mode=direct&page_size=100&plan_id=<PLAN_ID>`：每个代理的地址、端口、`valid`、最后验证时间
- 本机直连 `proxy.webshare.io` 会超时，需要走 `127.0.0.1:10808`；能直连的网络不需要。
- API key 等同账号凭据，排查完在 `https://proxy.webshare.io/userapi/keys` 撤销/重新生成。

## 账号与套餐状态

- 套餐：`active`，`shared/default`，250 GB，100 个代理。
- 订阅：月付，2026-12-04 03:48 → 2027-01-03，`will_renew=true`，失败付款 0。
- 用量（首次查询）：11.31 MiB / 2605 次请求，2566 成功（98.5%），39 失败，最后请求 06:29 UTC。
- 代理：`state=completed`，`is_proxy_used=true`，100/100 `valid=true`。
- 套餐类型是共享代理，不是住宅代理；出口 ASN 以机房为主，另有少量 ISP 段。这会影响目标站对代理 IP 的容忍度。

## 异常一：402 bandwidthlimit 与用量不符

### 现象

- 2026-12-04，100 个代理访问目标站时，97 个返回 `HTTP/1.1 402 Payment Required`，3 个超时（TCP 可达）。
- 响应头：`X-Webshare-Reason: bandwidthlimit`。
- 正文：`Bandwidth limit reached. Please upgrade to continue using the proxy.`
- 无认证时返回 407，说明用户名/密码有效；402 是套餐/账号级状态。

### 判断

- 250 GB 只用了 11.31 MiB，约 0.0044%，不可能是流量用尽。
- 402 由代理网关返回，发生在转发前；统计里没有对应的成功请求。
- 最可能是套餐开通/升级时的临时计费或带宽状态未同步，代理侧刷新后恢复；也可能是升级前 free 套餐（1 GB）的状态残留。
- 复测 0/100 再出现 402；复测后 100/100 访问 `https://example.com` 返回 200（首轮少量超时，单独复测均恢复）。

### 如果复发

- 查 `GET /api/v2/stats/aggregate/?plan_id=<PLAN_ID>` 的 `bandwidth_total`、`requests_total`、`last_request_sent_at`。
- 查 `GET /api/v2/subscription/plan/<PLAN_ID>/` 的 `status`、`bandwidth_limit`。
- 带上 402 响应头和上述字段联系 `support@webshare.io`；不要只凭“刚买”判断。

## 异常二：learn.chatgpt.com 的 TLS 重置

### 现象

- 100 个代理访问 `https://learn.chatgpt.com/docs` 全部失败：99 个 TLS `Connection reset`，1 个超时。
- 同一个代理用 `-k` 直接连 Vercel IP，并带 `Host: learn.chatgpt.com`，返回 200；HTML 与本地 10808 完全一致（400,767 字节，标题 `ChatGPT | ChatGPT Learn`）。
- 本地 10808（Cloudflare WARP 出口）访问同一地址返回 200。

### 判断

- 代理出口能到 Vercel，目标站内容也在；只有 SNI 为 `learn.chatgpt.com` 时被重置。
- 不是 402、带宽、密码或名单问题。
- 更像 OpenAI/Vercel 对 Webshare 这批代理 IP 的 SNI 过滤，或 Webshare 上游对 OpenAI 域名的过滤；从现象上无法百分百区分。
- 出口 ASN 很分散，不是单一机房问题。

### 可选方案

- 换 residential 套餐（更可能通过，但不保证），或继续用本地 10808。
- 到 Dashboard → Stats → Error 看是否有 `forbidden_host`；如果有，找 `compliance@webshare.io`。
- 不建议在生产中使用 `-k` + IP + Host 头的绕过方式：证书校验会失效，跳转和静态资源也可能出问题；只适合一次性抓取验证。

## 异常三：统计端点是账号级汇总

- `stats/aggregate` 对 `15087365`（active）和 `15087297`（cancelled free）返回完全相同的数据。
- 说明它不按 `plan_id` 区分，而是账号级汇总；看单套餐用量以 Dashboard 为准。
- 排查时不要用这个端点判断“某个套餐用了多少”，容易误判。

## 异常四：账号在排查前已有使用记录

- 首次查询时已有 2605 次请求 / 11.31 MiB，其中 83% 走美国代理（US 2172 次），不是均匀测试的分布。
- `is_proxy_used=true`，说明这套代理已经被使用过。
- 如果这不是本人操作，可能是卖家、子用户或其他持有凭据的人使用过。
- 建议：修改代理密码；撤销/轮换 API key；检查子用户和 IP 授权；向卖家确认账号所有权和交接前的使用记录。

## 最小 API 检查示例

```powershell
$key = Read-Host "Webshare API key"
$h = @{ Authorization = "Token $key" }
$b = "https://proxy.webshare.io"

$sub   = Invoke-RestMethod "$b/api/v2/subscription/" -Headers $h
$plan  = Invoke-RestMethod "$b/api/v2/subscription/plan/$($sub.plan)/" -Headers $h
$st    = Invoke-RestMethod "$b/api/v3/proxy/list/status?plan_id=$($sub.plan)" -Headers $h
$stats = Invoke-RestMethod "$b/api/v2/stats/aggregate/?plan_id=$($sub.plan)" -Headers $h

[pscustomobject]@{
  Plan       = $sub.plan
  Status     = $plan.status
  LimitGB    = $plan.bandwidth_limit
  UsedMiB    = [math]::Round($stats.bandwidth_total / 1MB, 2)
  Requests   = $stats.requests_total
  Last       = $stats.last_request_sent_at
  IsUsed     = $st.is_proxy_used
  Username   = $st.username
} | Format-List
```

如果本机直连超时，给 `Invoke-RestMethod` 加 `-Proxy "http://127.0.0.1:10808"`。

## 变更记录

- 2026-12-04：排查 402、API 状态、目标站拦截。
- 2026-12-07：整理为 API 与异常现象记录。
