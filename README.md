# 账号资产管家 · Account Hub

> 外贸多账号管理台 v1.0.0 — 设备 / 代理 / 账户 一站式台账

一个纯前端的单文件 SPA，专为管理跨平台多账户（TikTok、Facebook、LinkedIn、微信、WhatsApp 等）的从业者设计。零安装、零后端、零数据库依赖。

---

## ✨ 功能速览

| 模块 | 做了什么 |
|------|---------|
| **总览** | 资产卡片 + 平台账户统计 + 状态分布 + 自动风险预警（注册 IP 与登录代理地域一致性检查、同设备/同代理多账户关联提醒、注册地域缺失提醒） |
| **代理节点** | 按 IP 地域自动分组，支持来源配色（购买 / 自建 / 其他）、成本统计、纯净度手动回填、ip.net.coffee 检测入口 |
| **设备台账** | Macbook / Windows / iPhone / 安卓 / 指纹浏览器 五种类型，每台设备展示绑定账户数、存活/封禁统计 |
| **账户台账** | 22 个主流平台可选，支持按平台/状态/设备多维筛选，内置风险徽标标注地域不一致 |
| **登录门禁** | 首次使用设置本机账号密码（SHA-256 本地加盐），session 存 sessionStorage |
| **数据迁移** | 一键导出 JSON 备份、一键导入、清空、载入示例 |

**关键特性：**
- **地域一致性检测** — 自动比对「注册 IP 地域」与「当前登录 IP 地域 / 代理地域」，发现冲突立即高亮
- **关联风险提示** — 同一设备登录多个同平台账户、同一代理承载多个同平台账户都会自动预警
- **代理分组** — 选择代理后自动带出 IP 地域到账户表单，减少重复录入
- **纯净度手动回填** — 点弹窗跳转到 ip.net.coffee 检测页，实测后手动填入（纯前端无法自动读取跨域评分，这是技术限制，已在 UI 上明确标注）

---

## 🚀 怎么运行

**你只需要两样东西：** 一个现代浏览器（Chrome / Edge / Safari / Firefox 均可），以及下载的那个 `account-manager.html`。

### 方式一：直接双击（最简单）

```
下载 → 解压 → 双击 account-manager.html → 浏览器自动打开 → 首次设置密码
```

### 方式二：起个本地静态服务器（可选，遇到某些浏览器 localStorage 限制时用）

```bash
# Python 3
python3 -m http.server 8080

# 或者 Node.js
npx serve .
```

然后浏览器访问 `http://localhost:8080/account-manager.html`。

### 方式三：部署到公开站点（团队共用）

任何静态托管都行：GitHub Pages / Netlify / Cloudflare Pages / Vercel。把 `account-manager.html` 丢上去就能访问。

---

## 📦 下载

**最新版本：v1.0.0**

- 直接下载单文件：[account-manager.html](https://github.com/hengsheng-tissue/account-hub/releases/download/v1.0.0/account-manager.html)
- 或者下载压缩包：[account-manager-v1.0.0.zip](https://github.com/hengsheng-tissue/account-hub/releases/download/v1.0.0/account-manager-v1.0.0.zip)

> ⚠️ 发布链接会在你真正 push 到 GitHub 后自动生成，上面是占位符。

---

## 📁 数据存储说明

所有数据保存在浏览器本地的 **localStorage** 里，不会上传任何服务器。

| Key | 用途 |
|-----|------|
| `fx_acc_mgr_v1` | 全部业务数据（proxies / devices / accounts 三张表） |
| `fx_acc_mgr_auth_v2` | 本机账号密码（salt + SHA-256 hash） |
| `fx_acc_mgr_session_v2` | 当前登录状态 |

**数据结构示例：**

```js
db = {
  proxies: [{
    id, name, type, region, proto, addr,
    sourceType, sourceChannel, price, priceUnit,
    purity, purityDate, note
  }],
  devices: [{
    id, type, name, owner, model, color, sim,
    windows, host, regAcc, proxyId, ipRegion, note
  }],
  accounts: [{
    id, platform, name, nick, email, status,
    regDate, regRegion, regProxyId,
    deviceId, proxyId, currRegion,
    banDate, note, updated
  }]
}
```

### 为什么不自动检测纯净度？

这是纯前端的天然限制：
1. [ip.net.coffee](https://ip.net.coffee) 没有开放 API
2. 浏览器的同源策略阻止前端页面跨域读取检测页
3. 检测页需要在配置了目标代理的浏览器窗口里运行（不是在你的本机浏览器），所以前端也没法代劳

**正确的纯净度使用流程：** 点代理行的「检测」按钮 → 在配好该代理的浏览器里打开 ip.net.coffee → 记下评分 → 点「回填」输入实测值 + 自动记录检测日期。

### 换设备 / 清理缓存怎么办？

导出 JSON → 新浏览器打开 → 导入 JSON → 重新设置本机密码。

---

## 🎯 使用流程（推荐）

```
第 1 步：先录入代理节点 → 尽量把每个代理的 IP 地域填准
第 2 步：录入设备 → 线下电脑、iPhone、安卓、指纹浏览器窗口
第 3 步：录入账户 → 平台、账号名、注册地域、当前绑定的设备和代理
第 4 步：总览页自动检查 → 看风险预警清单
第 5 步：定期维护 → 纯净度、封禁日期、备注更新
```

**核心原则：注册 IP 地域 = 当前登录 IP 地域 ≈ 当前代理地域。** 不一致就有封号风险。

---

## 🔐 安全说明（重要）

这个应用的登录门禁是 **前端级别的本机门禁**，用途是「不让别人随手打开你的浏览器就能看到台账」。它做了以下几点：

- 密码用 SHA-256 + 随机 salt 存储在 localStorage
- 登录 session 存 sessionStorage（关闭浏览器标签即失效）
- 侧边栏底部有「锁定并退出」按钮

**但它不是服务器级安全。** 如果你需要：
- 多人共用同一份数据 → 加后端（Supabase 最省事，把 localStorage 读写换成 API）
- 真正的密码保护 → 后端 + HTTPS + session
- 敏感数据加密 → 加后端加密层

纯前端 SPA 做不到以上三点，这是架构决定的，不是没写。

---

## 🛠 技术栈

- **Vanilla JS**（零框架依赖）+ 原生 HTML/CSS
- ~1600 行单文件，解压后 88KB
- 无构建、无 npm、无 node_modules
- 内置 JSDOM 测试套件（见 `/test/` 目录，v1.0.0 附带 35 项断言）

---

## 📝 更新日志

### v1.0.0 (2026-12-03) — 第一版首发

- ✅ 代理 / 设备 / 账户 三模块完整 CRUD
- ✅ 按平台统计 + 点击筛选
- ✅ 地域一致性自动检测（高危预警）
- ✅ 同设备 / 同代理多账户关联预警
- ✅ 代理按地域自动分组
- ✅ 纯净度手动回填 + ip.net.coffee 检测入口
- ✅ 前端登录门禁（SHA-256 + salt）
- ✅ JSON 导入导出 + 示例数据
- ✅ 总览 → 代理 → 设备 → 账户 固定导航顺序
- ✅ 浅色精致界面（Linear 风格）
- ✅ 响应式布局（支持移动端）
- ✅ JSDOM 35 项回归测试全过

---

## 📄 License

MIT — 随便用，随便改，随便二次分发。

---

## 🤝 后续可选项

如果你发现：
- 需要多人共用同一份数据 → **加后端**（Supabase / Firebase 最省事，把 localStorage 换成 API 调用）
- 需要自动纯净度检测 → **加后端代理**（后端请求 ip.net.coffee 解析评分，绕过前端 CORS）
- 需要自定义域名 → **部署**（GitHub Pages / Netlify / Cloudflare Pages 都支持自定义域名）
- 需要密码找回 → **加邮箱发送**（需要后端 SMTP 服务）

v1.0.0 作为第一版，刻意保持了「零依赖、零后端、零安装」的轻量特性。未来迭代会按需加功能。

---

> 做这个项目的初衷：管理 20+ 跨平台账户时，Excel 台账太难维护，又不想搭一个重型后台。单文件 SPA 是这种场景下最合适的形态。
