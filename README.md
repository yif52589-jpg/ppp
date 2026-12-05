# QQ Music Vercel API（支持微信登录 VIP）

零依赖 Node.js Vercel Serverless 接口，专门适配 [index.html](../index.html)：

- **支持微信登录 QQ 音乐 VIP**（不需要绑定 QQ 号，自动识别 `wxuin` + `qm_keyst`/`qqmusic_key` + `login_type=2`）
- **同时支持 QQ 登录 VIP**
- **支持新版完整搜索**（带 Cookie 走 `DoSearchForQQMusicDesktop`，无 Cookie 自动回退联想搜索并自动补全专辑封面和 `media_mid`）
- **支持自动 `media_mid` 查询 + 多音质批量取链**（`flac` → `320` → `128` → `m4a` 自动降级，自动转 `https://`）
- **支持歌词与歌曲详情**

---

## 一、部署到 Vercel（2 分钟）

### 方法 A：直接替换现有 GitHub 仓库（推荐，域名不变）
1. 把本文件夹里的 3 个核心文件上传/覆盖到你部署 `qq-music-api-eight-rose.vercel.app` 所绑定的 GitHub 仓库根目录：
   - `api/index.js`
   - `vercel.json`
   - `package.json`
2. 推送后 Vercel 会自动重新部署（零依赖，几秒完成）。
3. （可选，推荐）在 Vercel 项目设置 → **Settings → Functions** 里把 Function Region 改为 **Singapore (`sin1`)** 或 **Hong Kong (`hkg1`)**，国内访问和腾讯接口连通性更稳。

### 方法 B：新建 Vercel 项目
1. 把本文件夹推送到新的 GitHub 仓库，在 Vercel 点击 **Add New → Project** 导入即可。
2. 部署完成后，在 `index.html` 的「我的 → ⋮ → 更换音源 → QQ音乐 → QQ音乐接口地址」填入新域名。

---

## 二、获取微信登录 QQ 音乐 VIP Cookie（无需 QQ 号）

1. 用电脑浏览器打开 `https://y.qq.com`，点击登录 → **微信扫码登录**；
2. 按 `F12` 打开开发者工具 → 切到 **Network（网络）**；
3. 在页面上随便点播一首歌，筛选栏输入 `musicu.fcg`；
4. 点开一条 `musicu.fcg` 请求 → 在 **Request Headers** 里复制完整的 **`Cookie`** 值（确认包含 `wxuin=` 以及 `qm_keyst=` 或 `qqmusic_key=`）。

---

## 三、配置 Cookie（两种方式任选其一）

- **方式 1（直接在网页填写）**：在 `index.html` 的「更换音源 → QQ音乐」里，**QQ 号留空**，把完整 Cookie 粘贴到 Cookie 框并点保存即可。
- **方式 2（配在 Vercel 环境变量，更方便跨设备）**：
  在 Vercel 项目 → **Settings → Environment Variables** 添加：
  - Key: `QQ_MUSIC_COOKIE`
  - Value: 粘贴完整 Cookie 字符串
  然后点击 **Redeploy** 重新部署生效。

> 提示：部署完成后，浏览器直接访问 `https://你的域名/user/getCookie`，看到 `"loginType": "wechat"` 且 `"hasKey": true` 即表示微信 VIP 登录态配置成功。QQ 音乐网页 Cookie 有效期通常约 3 天，到期后重新复制替换即可。
