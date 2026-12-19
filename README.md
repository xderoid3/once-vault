# Once Vault · 每日限 2 人上传的共享资源库（GitHub Pages 版）

纯静态方案，托管在 GitHub Pages 上即可运行：

- `index.html`：主页面（保持以前那版）—— 在网页里选文件上传、搜索资源库、下载原文件；支持拖拽/点击选择，`.apk` 在浏览器本地解析图标、应用名、包名、版本、minSdk / targetSdk 与权限数量。
- `once-vault.apk`：**网页打包版安卓客户端**（WebView 壳，assets 里内嵌同一份 `index.html`）。打开即是本页面：可选文件上传、搜索，点下载由原生分块下载并保存到手机「下载」目录；页面里的「下载 APK 客户端」「上传端 APK」按钮在客户端内会由原生把安装包保存到手机。网页本身新增了醒目的「⬇ 下载 APK 客户端（安卓版）」按钮，指向同目录的 `once-vault.apk`。
- `once-vault-uploader.apk`：**可选的**安卓上传端（Java 原生界面），装好后在手机上选文件上传到同一个公共资源库；和网页共用同一份索引、名额与文件分块数据。不想用它的话，只用 `index.html` 也能正常上传。

规则：

- **每天限 2 人上传**：全站按北京时间每天开放 2 个上传名额，抢完即止，次日 00:00 重置。
- **每人每天上限 1 次**：网页按浏览器（localStorage 日期标记 + Cookie + 上传记录里的设备 ID 三重判断），上传端按设备（本地上传日期 + 设备 ID）判定，次日 00:00 自动恢复。
- **APK 和普通文件共用同一个资源库**，所有人可在下载页搜索并下载。

## 部署到 GitHub Pages（免费、长期有效）

1. 在 GitHub 新建一个仓库（免费账号请选择 **Public**）。
2. 把本目录的 `index.html`、`once-vault.apk` 上传到仓库**根目录**（`README.md`、`once-vault-uploader.apk` 可按需一并上传）。
3. 打开仓库 **Settings → Pages**。
4. **Source** 选择 `Deploy from a branch`，**Branch** 选 `main`，目录选 `/ (root)`，点击 **Save**。
5. 等待约 1~2 分钟，访问 `https://<你的用户名>.github.io/<仓库名>/` 即可。

> GitHub Pages 对公开仓库免费托管，没有 140 天过期限制。免费版软限制：站点 ≤ 1 GB、每月流量 ≤ 100 GB。

## 数据存在哪里（重要）

GitHub Pages 本身不能写数据库，网页和上传端使用同一个免费公共键值云 **kvdb.io** 匿名公共桶（`KV_BASE = https://kvdb.io/N1KGcaxxMTGdpwLFsaxZfC`，写在 `index.html` 和 `MainActivity.java` 两处）：

- `index_v2`：资源索引（所有上传文件的元数据，下载页搜索与列表都读它）
- `slot_YYYY-MM-DD_1/2`：每日 2 个上传名额的占用记录（3 小时过期保护）
- `file_{id}_{n}`：文件本体按 1MB 分块存储（4 路并发上传/下载）
- `icon_{id}`：96×96 的 APK 图标（PNG dataURL）

> 更换存储桶时需要同步修改 `index.html` 的 `KV_BASE` 与 `uploader_src/MainActivity.java` 的 `KV_BASE`，并重新构建 APK。

稳定性说明：kvdb.io 是免费无承诺服务，键长时间不被访问（约 30 天）可能被回收，也可能偶尔变慢或失败。页面每次打开都会自动读取索引为它续期；若想让文件长期保留（例如超过 140 天），需要有人定期打开页面并下载文件。如需绝对稳定，请把存储换成自己的服务器或数据库。

## 可选：重新构建网页打包版 APK（once-vault.apk）

```bash
mkdir -p apk_src/assets && cp index.html apk_src/assets/index.html && cp once-vault-uploader.apk apk_src/assets/
python3 ~/.doubao/agent_mode/workspace/.user_skills/apk-builder/scripts/build_apk.py \
  --lang java --java-src "$PWD/apk_src/MainActivity.java" --activity MainActivity \
  --app-name "Once Vault" --package com.oncevault.app --version 1.0 \
  --permissions internet,android.permission.WRITE_EXTERNAL_STORAGE \
  --assets-dir "$PWD/apk_src/assets" --min-sdk 21 --target-sdk 26 --out "$PWD/once-vault.apk"
```

## 可选：重新构建上传端 APK

```bash
python3 ~/.doubao/agent_mode/workspace/.user_skills/apk-builder/scripts/build_apk.py \
  --lang java --java-src "$PWD/uploader_src/MainActivity.java" --activity MainActivity \
  --app-name "Once Vault 上传端" --package com.oncevault.uploader --version 1.0 \
  --permissions internet --min-sdk 21 --target-sdk 26 --out "$PWD/once-vault-uploader.apk"
```

## 已知限制

- “每台设备每天上限 1 次”按设备生效：清除上传端应用数据、卸载重装会被视为新的设备，但全站每日 2 个名额依然有效。
- 单文件上限 **200MB**（1MB 一块，分块越多上传/下载越慢，也越容易触发 kvdb 的请求频率限制）；**选择的文件超过 200MB 会被拒绝，并且该设备/浏览器连续 2 天不能再上传（含今天和明天），后天 00:00 自动恢复**（不占用全站每日 2 个名额）。
- 手机安装 APK 时如提示“未知来源”，需要在系统设置里允许该浏览器/文件管理器安装未知应用。
- 上传内容由访客提供且所有人可见，请勿上传隐私文件；公共桶没有鉴权，删除桶内数据需要持有桶 ID（已在页面中公开），请勿用于敏感用途。