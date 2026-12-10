# wisgathpackaging.com → www.wisgath.com 跳转站

一个零依赖的跳转页面 + 各平台跳转配置。目标：**任何人访问 `wisgathpackaging.com` / `www.wisgathpackaging.com`，立即自动跳转到 `https://www.wisgath.com/`**。

---

## 0. 先说两个必须先确认的事实

我在 2026-12-10 实际做了 DNS 解析和 HTTP 探测：

| 检查项 | 结果 |
|---|---|
| `wisgathpackaing.com`（你消息里写的） | ❌ **无任何 DNS 记录**，域名不存在 |
| `wisgathpackaging.com`（正确的拼写） | ✅ 有 A 记录，指向 Cloudflare |
| `www.wisgathpackaging.com` | ⚠️ 走 Cloudflare 代理，返回 **HTTP 522（源站连接超时）** |
| `www.wisgath.com` | ✅ 301 到 `https://wisgath.com/`，站点正常（WISGATH 玻璃包装） |

**结论：**
1. 真正注册的是 **`wisgathpackaging.com`**（packaging 拼写正确），下文都按这个域名做。
2. 这个域名**已经在 Cloudflare 里托管**，但橙色云后面的源站是不通/没部署的 —— 所以现在直接打开是 522 错误页，**不是** 404。这意味着：光上传一个静态页面是打不开的，必须解决"谁来响应请求"的问题。
3. 正因为域名已经在 Cloudflare，**最省事、最可靠、0 成本的做法是用 Cloudflare 的 Redirect Rule（方案 A），根本不需要服务器和静态页面**。静态页面作为备选（方案 B）。

---

## 1. 文件说明

```
wisgath-packaging-redirect/
├── index.html            ← 跳转页（meta refresh + JS 双保险，带品牌兜底界面）
├── 404.html              ← 兜底页：任何不存在的路径也都跳转
├── robots.txt            ← 允许抓取（页面本身带 noindex）
├── .htaccess             ← Apache / LiteSpeed：宝塔、cPanel、虚拟主机用
├── _redirects            ← Netlify / Cloudflare Pages 用
├── vercel.json           ← Vercel 用
├── nginx.conf.example    ← 自建 nginx 用
└── README.md             ← 本文件
```

`index.html` 的特性：
- 3 层跳转保障：**meta refresh**（不支持 JS 的环境也能跳）+ **JS `location.replace`**（不污染浏览器历史，按"后退"能回到来路）+ 手动按钮
- 自动**保留 `?utm_...`、`?gclid=` 等投放参数**，Google Ads / 社媒广告的归因数据不会丢
- 350ms 内完成跳转，几乎无白屏；万一网络慢，用户看到的是品牌化的引导页而不是空白页
- 页面带 `<meta name="robots" content="noindex, nofollow">`，避免跳转页本身被搜索引擎收录
- 无外部依赖、无字体请求、体积 < 6KB，移动端优先，支持 `prefers-reduced-motion`

---

## 2. 方案 A（强烈推荐）：Cloudflare Redirect Rule

**优点**：不需要服务器、不需要证书、不需要上传任何文件、立刻生效、返回真正的 **301**（SEO 最友好），且 522 问题一并消失（请求在 Cloudflare 边缘就被跳走了，根本不会回源）。

### 控制台操作（约 2 分钟）

1. 登录 <https://dash.cloudflare.com>，选 **wisgathpackaging.com** 这个 zone
2. 左侧菜单 **Rules（规则）→ Redirect Rules（重定向规则）→ Create rule（创建规则）**
3. 按下面填写：

| 字段 | 填入 |
|---|---|
| Rule name | `packaging-domain-to-main` |
| When incoming requests match | **All incoming requests**（或用 Custom filter expression：`http.host contains "wisgathpackaging.com"`） |
| Type | **Static** |
| URL | `https://www.wisgath.com` |
| Status code | **301** |
| Preserve query string | ✅ 勾选 |
| Preserve path suffix | ❌ 不勾（老域名深层链接在主站不存在，统一到首页） |

4. **Deploy / Save**

### 顺手做的两件小事

- **Always Use HTTPS**：SSL/TLS → Edge Certificates → 打开 `Always Use HTTPS`（避免 http 明文访问）
- **清掉没用的源站记录**：现在 `www` 和根域都指向一个不通的源站（522 的来源）。规则生效后它们不会被访问到，但建议把那条 A/AAAA 记录删掉或改成"仅 DNS 的占位"，避免以后排查时误导。

### 验证

```powershell
# 应看到 301 且 Location 为 https://www.wisgath.com/
curl.exe -sS -I https://www.wisgathpackaging.com/
curl.exe -sS -I "https://www.wisgathpackaging.com/?utm_source=test"
```

---

## 3. 方案 B：上传静态页面到任意主机

适用于：你不想动 Cloudflare 规则，或者想保留 Cloudflare 但把源站指到一台真实服务器 / 对象存储。

### 通用步骤

1. 把 `index.html`、`404.html`、`robots.txt` 上传到站点根目录（`public_html` / `wwwroot` / 发布目录）
2. 按主机类型**额外**上传对应的配置文件：
   - Apache / 宝塔 / cPanel → `.htaccess`
   - Netlify / Cloudflare Pages → `_redirects`
   - Vercel → `vercel.json`
   - 自建 nginx → 参考 `nginx.conf.example`
3. 确认 DNS 已指向该主机（Cloudflare 里把 A 记录改成新服务器 IP，橙色云可留可关）

> ⚠️ **只上传 `index.html` 的效果**：只有首页会跳；访问 `xxx.com/任何路径` 会得到主机默认 404。要么加 `.htaccess` / `_redirects`，要么一定要放 `404.html`。

### 各平台要点

| 主机类型 | 关键动作 |
|---|---|
| 宝塔面板 | 建站 → 根目录放文件 → 「伪静态」选 `thinkphp`/`laravel` 之外的自定义，或直接把 `.htaccess` 放进去；Apache 需 `AllowOverride All` |
| cPanel 虚拟主机 | 文件管理器上传到 `public_html`，`.htaccess` 默认生效 |
| Cloudflare Pages | 直接把整个文件夹拖进去部署，`_redirects` 自动生效 |
| 阿里云 OSS / 腾讯云 COS | 开「静态网站托管」，把 `index.html` 设为默认首页、`404.html` 设为错误页 |
| 自建 nginx | 用 `nginx.conf.example`，`nginx -t` 后 reload |

---

## 4. 方案 C：纯 DNS（不推荐，仅备用）

如果域名和主站都托管在同一家 DNS（且支持 `URL 转发` / `Web Redirect` 记录），可以建一条：

```
主机记录: @  →  记录类型: URL转发  →  目标: https://www.wisgath.com/  →  301
主机记录: www →  同上
```

**为什么不推荐**：Cloudflare 本身不提供这种记录（它要求用 Redirect Rule）；国内服务商的 URL 转发常被微信/部分浏览器拦截，且无法保证 301。

---

## 5. 上线后检查清单

- [ ] `http://wisgathpackaging.com`、`https://wisgathpackaging.com`、`https://www.wisgathpackaging.com` 三个入口都能一跳到位
- [ ] 返回码是 **301**（不是 302/307），`Location` 正确
- [ ] 带参数访问时参数被保留：`?utm_source=test` 能出现在落地页 URL
- [ ] 手机浏览器 + 微信内置浏览器各测一次
- [ ] 主站 GSC / 百度站长里把新域名验证并提交「地址更改」（可选，老域名无历史权重时意义不大）
- [ ] 主站 `wisgath.com` 的 Google Analytics / GSC 能看到来自新域名的流量（referral 为 `wisgathpackaging.com` 或直接流量）

---

## 6. 需要改跳转目标时

- `index.html`：改 **第 14 行** `<meta http-equiv="refresh">` 里的 URL **和第 179 行 JS 里的 `var TARGET`**（两处都要改）
- `404.html`：同上
- `.htaccess` / `_redirects` / `vercel.json` / `nginx.conf.example`：改文件里的 `https://www.wisgath.com/`

> 想让品牌过渡页多停留一会儿（比如 1.5 秒）？把 `index.html` 第 14 行的 `content="0"` 改成 `content="2"`，并把第 180 行的 `var DELAY = 350` 改成 `1500`。建议不要超过 2 秒 —— 跳转站停留太久会被访客当成死链。

> 目前跳转目标是 `https://www.wisgath.com/`（和你给的一致）。注意主站自己会把 `www.wisgath.com` 再 301 到 `wisgath.com`（裸域），所以最终会有一次额外跳转。如果你想去掉这一跳，把目标直接改成 `https://wisgath.com/` 即可 —— 只需改一处常量。
