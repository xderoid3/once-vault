# Once Vault · 每日限 2 人上传的共享资源库（GitHub Pages 版）

纯静态方案，托管在 GitHub Pages 上即可运行：

- `index.html`：主页面 —— 在网页里登录 / 注册账号后选文件上传、搜索资源库、下载原文件；`.apk` 在浏览器本地解析图标、应用名、包名、版本、minSdk / targetSdk 与权限。
- `once-vault.apk`：**网页打包版安卓客户端**（WebView 壳，内嵌同一份 `index.html`）。打开即是本页面，支持登录 / 注册、安全检测、选文件上传、搜索，点下载由原生分块下载并保存到手机「下载」目录；页面里的「下载 APK 客户端」按钮在客户端内会把自身安装包保存到手机。

## 规则

- **每天限 2 人上传**：全站按北京时间每天开放 2 个上传名额，抢完即止，次日 00:00 重置。
- **每人每天上限 1 次（按账号）**：登录账号每天最多成功上传 1 次，次日 00:00 自动恢复；浏览器本地另有设备标记辅助判断。
- **单文件最大 200MB**：超过 200MB 直接被拒绝，并且该账号（及本机）**连续 2 天不能再上传**（含今天和明天），后天 00:00 恢复；不占用全站每日 2 个名额。
- **安全检测**：选择文件后上传前本地自动检测 —— `.exe / .bat / .js / .sh / .msi / .ps1` 等可执行与脚本类后缀直接拦截（不消耗名额）；APK 命中读取短信、通讯录、相机、录音、定位、悬浮窗、无障碍、设备管理器等敏感权限时警告，需再次确认才能上传；其余显示通过。仅做浅层过滤，不能替代专业杀毒。

## 账号系统

- 上传前必须登录；搜索、下载无需登录。
- 账号存于共享资源库 kvdb.io 公共桶的 `user_{小写用户名}` 键：`{u, uid, salt, hash, ts, banUntil}`，密码只保存**加盐 SHA-256 迭代 2000 次的哈希**，不保存明文。
- 没有邮箱验证和找回密码，这是纯前端 + 公共桶的轻量账号系统，请勿使用重要密码。

## 开发者（管理员）系统

- **自动领取**：页面启动时向 ipify 获取访客 IP；如果共享桶里还没有 `dev_admin`，**第一个访问页面的 IP 自动登记为开发者（管理员）**，之后只有这个 IP 访问时才会在顶栏看到「🛠 开发者」并在资源库下方看到「开发者控制台」。普通访客完全看不到这个面板。
- **文件管控**：可删除任意已上传文件（同时删除 `index_v2` 记录、全部 `file_{id}_{n}` 分块和图标）；可在「🖼 图标相册」里查看所有 APK 图标并单独「删图标」或「删文件」。
- **封号 / 解封**：按用户名写入 `user_{用户名}` 的 `banUntil = "9999-12-31"`（永久封禁，可解封恢复）。封号后该账号仍可登录、搜索、下载，但上传区显示「该账号已被开发者封禁 · 不能上传」，无法上传文件；已上传的文件需由管理员手动删除。
- **自愿人工审核**：`settings` 键的 `manualReview` 默认 `false`（关闭 = 不进行人工，上传后直接公开）。管理台可随时一键开启：开启后新上传文件的索引带 `review: "pending"`，不会出现在公开资源库，只出现在管理台「⏳ 待审核」；管理员点「✅ 通过」改为 `approved` 后才公开，或点「🗑 拒绝并删除」彻底清除，也可「一键通过全部待审核」。
- 管理员没有密码，只按 IP 判定；手机流量 IP 变化后可能不再显示控制台（重新访问若 IP 已变则需换回原网络，或直接改桶里的 `dev_admin.ip`）。

## 部署到 GitHub Pages

1. GitHub 新建公开仓库，把 `index.html`、`once-vault.apk`（以及本 README）上传到仓库根目录。
2. 仓库 **Settings → Pages** → Source 选 `Deploy from a branch`，Branch 选 `main`，目录 `/ (root)`，保存。
3. 等 1~2 分钟访问 `https://<用户名>.github.io/<仓库名>/`。

线上地址：https://xderoid3.github.io/once-vault/

## 数据存在哪里

免费公共键值云 kvdb.io 的匿名公共桶 `KV_BASE = https://kvdb.io/N1KGcaxxMTGdpwLFsaxZfC`：

- `index_v2`：资源索引（所有上传文件的元数据）
- `slot_YYYY-MM-DD_1/2`：每日 2 个上传名额的占用记录（3 小时过期保护）
- `file_{id}_{n}`：文件本体按 1MB 分块存储（4 路并发上传 / 下载）
- `icon_{id}`：96×96 的 APK 图标（dataURL）
- `user_{用户名}`：账号记录（盐、密码哈希、禁传截止日期 banUntil；管理员封号时 banUntil = `9999-12-31`，并带 banReason / banAt / banBy / prevBanUntil）
- `dev_admin`：开发者（管理员）记录 `{ip, ts, role}`，首个访问并领取的 IP
- `settings`：全站设置 `{manualReview: true/false}`，是否开启人工审核（默认关闭）

> 更换存储桶需同步修改 `index.html` 里的 `KV_BASE` 与 `apk_src/MainActivity.java` 里的 `KV_BASE`，并重新打包 `once-vault.apk`。

稳定性说明：kvdb.io 是免费无承诺服务，键约 30 天不被访问可能被回收，偶尔可能变慢或失败；页面每次打开会读取索引为其续期。公共桶没有鉴权，拿到桶 ID 就能读写，请勿存放敏感数据。

## 可选：重新构建网页打包版 APK

```bash
mkdir -p apk_src/assets && cp index.html apk_src/assets/index.html
python3 ~/.doubao/agent_mode/workspace/.user_skills/apk-builder/scripts/build_apk.py \
  --lang java --java-src "$PWD/apk_src/MainActivity.java" --activity MainActivity \
  --app-name "Once Vault" --package com.oncevault.app --version 1.3 \
  --permissions internet,android.permission.WRITE_EXTERNAL_STORAGE \
  --assets-dir "$PWD/apk_src/assets" --min-sdk 21 --target-sdk 26 --out "$PWD/once-vault.apk"
```
