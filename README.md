# Fantas ACA · 接手入口

先读 [公共项目整理规范](https://github.com/achikko111/Fantas-ACA) 与 [三地同发规程](https://github.com/achikko111/Fantas-ACA)。

- 类型：Android 原生阅读器应用（Kotlin 自绘书页 / PDF / 手写内核 + React WebView 书架与设置壳）。
- 活工程：`D:/AI/Platform/Working_area/Wb_area/2026-12-17-15-02-30/moonbeam-ink`（不在本目录内，路径写死在此）。
- 接手摘要：`00_START_HERE/00_START_HERE.md`；问题与解决方案总表：`03_DevLogs/01_问题与解决方案总表.md`；4.x 重构与版本线：`03_DevLogs/04_4.x_原生重构记录.md`。
- 当前版本：平板端 **Fantas ACAx** 4.66.41（versionCode 46641，包名 `com.fantas.acax`，应用标签 `Fantas ACAx`）；手机端 **Fantas ACAc** 4.67.33（versionCode 46733，包名 `com.fantas.acac`，应用标签 `Fantas ACAc`）。
- 交付产物：`Fantas-ACAx-Tablet-4.66.41.apk`（19,383,868 字节）与 `Fantas-ACAc-Phone-4.67.33.apk`（22,609,916 字节）；SHA-256 见下方。
- 重要变更：4.x 全线升级为 Kotlin 原生阅读 / 手写内核，平板与手机包名分别为 `com.fantas.acax` / `com.fantas.acac`，与 3.1.x / 2.3.x（`com.fantas.aca` / `com.fantas.aca.phone`）**不同包名，不能覆盖安装或自动继承旧数据**，旧版仍保留下载，可与新版共存；数据迁移请使用全量备份导出 / 恢复。
- 构建：平板 `gradle :app:assembleStableRelease --offline`（或用 `node scripts/build-android.mjs --target=stable`）；手机 `gradle :app:assemblePhoneRelease --offline` 或 `node scripts/build-android.mjs --target=phone`（工程自 4.x 起阅读页由 `NativeReaderActivity` 原生内核承载，书架 / 设置仍为冻结前端壳）。
- 质量门：`npm run typecheck`；`node --test tests/smoke.mjs`（127 项，111 通过 / 16 项既有基线失败）；`apksigner verify --verbose`；`aapt2 dump badging`。
- 未验证项：**Fantas ACAx 4.66.41 / Fantas ACAc 4.67.33 尚未做真机端到端实测**（构建机未连接设备）——EPUB 排版修复与版式缓存失效（升级后打开此前排版异常的书是否恢复首行缩进、段距与左侧对齐）、放大后书写缩回全屏可见性、手写参数关闭重开后恢复、橡皮 1.6dp 下限、横竖屏切换进度保留、PDF 横竖屏比例与选区词间空格、笔迹密集页滑动 / 放大跟手与省电，以及此前手写态长按 0.5s 起选、平板放大镜取景、选区工具条精简、网页小窗自反色等均需真机复核；4.66.26 及更早历史版本的未验证项保持未验证。Gradle lint 离线不可用（缺 `lint-gradle:31.7.3` 缓存），未在本轮执行。
- 隐私红线：真实凭据、token、Cookie、密钥库、含令牌日志不进本目录的公开副本，不上传 GitHub 或网站。

## 下载

- 当前版本：平板端 Fantas ACAx 4.66.41（Tag `v4.66.41-57`，Latest）；手机端 Fantas ACAc 4.67.33（Tag `v4.67.33-57`）
- Fantas ACAx 平板端 4.66.41（`com.fantas.acax`，versionCode 46641）：[Fantas-ACAx-Tablet-4.66.41.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.66.41-57/Fantas-ACAx-Tablet-4.66.41.apk)
  - SHA-256：`1539DEC16E3A8457A67F84534B5DFE6D23AFAE2D7B4433AD686B15AAE50190B0`
- Fantas ACAc 手机端 4.67.33（`com.fantas.acac`，versionCode 46733）：[Fantas-ACAc-Phone-4.67.33.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.67.33-57/Fantas-ACAc-Phone-4.67.33.apk)
  - SHA-256：`7AB30D6274118D7056DB807068D3B0B50DF339C9626B333A81E5F307F5566D42`
- 校验清单：[SHA256SUMS.txt](https://github.com/achikko111/Fantas-ACA/releases/download/v4.66.41-57/SHA256SUMS.txt)（166 行，含全部本地归档 APK）
- 说明：4.66.41 / 4.67.33 与 4.66.26 / 4.67.25、4.66.23 / 4.67.25、4.66.22 / 4.67.24、4.66.21 / 4.67.23、4.66.4 / 4.67.6 及此前 4.x 版本同包名同签名，可直接覆盖安装保留数据；本版累积 4.66.27–4.66.41 / 4.67.26–4.67.33：修复部分 EPUB 首行缩进、段距与左侧对齐，修正版式缓存失效（升级后首次打开已缓存书会重新解析 / 分页一次）；平板端另含手写笔迹层与渲染优化（放大书写缩回全屏可见、笔迹密集页滑动与放大跟手）、手写参数记忆、橡皮最小半径 1.6dp、笔尖上限 16dp、横竖屏切换保留阅读进度、PDF 横竖屏比例与选区空格、移除快速模型入口、选区金色区域与细竖条手柄；手机端 `IS_PHONE` 下不显示手写笔迹。与下方 3.1.20 / 2.3.13 及更早版本**不能覆盖安装**，旧版继续保留供下载与迁移备份。
- 4.x 上一公开版（4.66.26 / 4.67.25，同包名同签名，可覆盖升级）：
- Fantas ACAx 平板端 4.66.26（`com.fantas.acax`，versionCode 46626）：[Fantas-ACAx-Tablet-4.66.26.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.66.26-56/Fantas-ACAx-Tablet-4.66.26.apk)
  - SHA-256：`28CB82616C97886BC7DF668DE9370CA9EEAE8B78332D62E972D99EE4085E2EE4`
- Fantas ACAc 手机端 4.67.25（`com.fantas.acac`，versionCode 46725）：[Fantas-ACAc-Phone-4.67.25.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.67.25-54/Fantas-ACAc-Phone-4.67.25.apk)
  - SHA-256：`4C1D9F738D6E1EE5277EADF246E2D97DB0A7FC1F8219173E418562E9E0ACC9C8`
- 4.x 上一公开版（4.66.23 / 4.67.25，同包名同签名，可覆盖升级）：
- Fantas ACAx 平板端 4.66.23（`com.fantas.acax`，versionCode 46623）：[Fantas-ACAx-Tablet-4.66.23.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.66.23-55/Fantas-ACAx-Tablet-4.66.23.apk)
  - SHA-256：`F301A08484A872A433B04064D73EB8ECF272E21B03203B2E5A80CCB2C4FD869E`
- Fantas ACAc 手机端 4.67.25（`com.fantas.acac`，versionCode 46725）：[Fantas-ACAc-Phone-4.67.25.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.67.25-54/Fantas-ACAc-Phone-4.67.25.apk)
  - SHA-256：`4C1D9F738D6E1EE5277EADF246E2D97DB0A7FC1F8219173E418562E9E0ACC9C8`
- 4.x 上一公开版（4.66.22 / 4.67.24，同包名同签名，可覆盖升级）：
- Fantas ACAx 平板端 4.66.22（`com.fantas.acax`，versionCode 46622）：[Fantas-ACAx-Tablet-4.66.22.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.66.22-54/Fantas-ACAx-Tablet-4.66.22.apk)
  - SHA-256：`C6B4FDD209F18683B144FAADE3390C1B6625F1226B557B55D22776040662E768`
- Fantas ACAc 手机端 4.67.24（`com.fantas.acac`，versionCode 46724）：[Fantas-ACAc-Phone-4.67.24.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.67.24-53/Fantas-ACAc-Phone-4.67.24.apk)
  - SHA-256：`01DD7E489C39FB50A07D21246ABA68A78B4CF037E2780811B1B9B01370E3D154`
- 4.x 更早公开版（4.66.21 / 4.67.23，同包名同签名，可覆盖升级）：
- Fantas ACAx 平板端 4.66.21（`com.fantas.acax`，versionCode 46621）：[Fantas-ACAx-Tablet-4.66.21.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.66.21-53/Fantas-ACAx-Tablet-4.66.21.apk)
  - SHA-256：`847D339AC1737BBBDB38C3908A62C641E736903F8E52C8F44E78EA3F3F53FC6F`
- Fantas ACAc 手机端 4.67.23（`com.fantas.acac`，versionCode 46723）：[Fantas-ACAc-Phone-4.67.23.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.67.23-52/Fantas-ACAc-Phone-4.67.23.apk)
  - SHA-256：`1F105936E812BE526F166FAB296B6F231C59BA47D568007E4A2D82186F2E42A7`
- 4.x 更早公开版（4.66.4 / 4.67.6，与当前版同包名同签名，可覆盖升级）：
- Fantas ACAx 平板端 4.66.4（`com.fantas.acax`，versionCode 46604）：[Fantas-ACAx-Tablet-4.66.4.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.66.4-51/Fantas-ACAx-Tablet-4.66.4.apk)
  - SHA-256：`12E9DF3E0DBDE149803FCECF0B9062D4A8EE291FE804B541206FCB8F16AAA3A7`
- Fantas ACAc 手机端 4.67.6（`com.fantas.acac`，versionCode 46706）：[Fantas-ACAc-Phone-4.67.6.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.67.6-50/Fantas-ACAc-Phone-4.67.6.apk)
  - SHA-256：`77C36FC5900FD06F29002F08BCCC92E57ED4D0193B10FD9DDC0BF5D8B2587455`
- 4.x 更早公开版（4.65.0，同包名同签名，可覆盖升级）：
- Fantas ACAx 平板端 4.65.0（`com.fantas.acax`，versionCode 46500）：[Fantas-ACAx-Tablet-4.65.0.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.65.0-49/Fantas-ACAx-Tablet-4.65.0.apk)
  - SHA-256：`98B02F590A20D76A8E717D0D441F6A81E101D5FA3C39820EF1ACEA082EE6828`
- Fantas ACAc 手机端 4.65.0（`com.fantas.acac`，versionCode 46500）：[Fantas-ACAc-Phone-4.65.0.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.65.0-48/Fantas-ACAc-Phone-4.65.0.apk)
  - SHA-256：`50022DD447C44D0E88A1B9788854CA9E93873345DCC3187CE1369FC591439906`
- 4.x 更早版本（4.49.0）：
- Fantas ACAx 平板端 4.49.0（`com.fantas.acax`，versionCode 44900）：[Fantas-ACAx-Tablet-4.49.0.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.49.0-47/Fantas-ACAx-Tablet-4.49.0.apk)
  - SHA-256：`1E4AA66982F30C64D53D0229D3B4687F32E58C159BB7B5FD2AE2F31140686DF7`
- Fantas ACAc 手机端 4.49.0（`com.fantas.acac`，versionCode 44900）：[Fantas-ACAc-Phone-4.49.0.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v4.49.0-46/Fantas-ACAc-Phone-4.49.0.apk)
  - SHA-256：`542C19C0901D700118DE4130EF2496B46A8BF0A301E338EE3E5B8E5DFC124C72`
- 历史版本（3.1.20 / 2.3.13 及更早，兼容旧包名）：
- Fantas ACAc 手机端 2.3.13（`com.fantas.aca.phone`，versionCode 20313）：[Fantas-ACA-Phone-2.3.13-arm64-v28.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.13-38/Fantas-ACA-Phone-2.3.13-arm64-v28.apk)
  - SHA-256：`92493DC33F1A0E537C07FD4F38D0131BA790BA0889A0DD46A461A1DB9FC5CDAD`
- Fantas ACAx 平板端 3.1.20（`com.fantas.aca`，versionCode 30120）：[Fantas-ACA-3.1.20-arm64-v30.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v3.1.20-39/Fantas-ACA-3.1.20-arm64-v30.apk)
  - SHA-256：`2ED82F2EE140FE4E8A855C15D64FCEDC1ED04D9C1BF6452B6C7D6816AB756D18`
- Fantas ACAc 手机端 2.3.11（`com.fantas.aca.phone`，versionCode 20311）：[Fantas-ACA-Phone-2.3.11-arm64-v26.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.11-37/Fantas-ACA-Phone-2.3.11-arm64-v26.apk)
  - SHA-256：`E8F4076D5772079BDE49E978A199084A98020107E3224A9EAC99EAEA1060D923`
- Fantas ACAx 平板端 3.1.18（`com.fantas.aca`，versionCode 30118）：[Fantas-ACA-3.1.18-arm64-v28.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v3.1.18-35/Fantas-ACA-3.1.18-arm64-v28.apk)
  - SHA-256：`36A4DBDBAFC6FCC07EB54C7D4A878515CDB6D3DB84CB319F8194AF8286F59C26`
- Fantas ACAc 手机端 2.3.10（`com.fantas.aca.phone`，versionCode 20310）：[Fantas-ACA-Phone-2.3.10-arm64-v25.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.10-36/Fantas-ACA-Phone-2.3.10-arm64-v25.apk)
  - SHA-256：`8C825AD8394778E96B1FB72F9A74D2BA2987A6259D92DD3B2446116DEC7E227D`
- Fantas ACAx 平板端 3.1.16（`com.fantas.aca`，versionCode 30116）：[Fantas-ACA-3.1.16-arm64-v26.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v3.1.16-33/Fantas-ACA-3.1.16-arm64-v26.apk)
  - SHA-256：`F1E796024A144B5FBC6045E6C8AAB9C4BF64DAF11629B1059F8299701B88029F`
- Fantas ACAc 手机端 2.3.8（`com.fantas.aca.phone`，versionCode 20308）：[Fantas-ACA-Phone-2.3.8-arm64-v23.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.8-34/Fantas-ACA-Phone-2.3.8-arm64-v23.apk)
  - SHA-256：`1676B849008019FD5E2844576002C4720BE0A309ADF391F18B0A7DC09727DE6D`
- Fantas ACAx 平板端 3.1.15（`com.fantas.aca`，versionCode 30115）：[Fantas-ACA-3.1.15-arm64-v25.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v3.1.15-31/Fantas-ACA-3.1.15-arm64-v25.apk)
  - SHA-256：`049A8DEB69C43F645D0D7EFBE80BD2226A395F4A2A32A8432840D0D9DB023AED`
- Fantas ACAc 手机端 2.3.7（`com.fantas.aca.phone`，versionCode 20307）：[Fantas-ACA-Phone-2.3.7-arm64-v22.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.7-32/Fantas-ACA-Phone-2.3.7-arm64-v22.apk)
  - SHA-256：`D3DD5E6143302A7C6327C5B375DB826275B30AE8C56280FB6C97106DA6105D3D`
- Fantas ACAx 平板端 3.1.14（`com.fantas.aca`，versionCode 30114）：[Fantas-ACA-3.1.14-arm64-v24.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v3.1.14-29/Fantas-ACA-3.1.14-arm64-v24.apk)
  - SHA-256：`1327A9E6A9235C58E58E811F67D192C90172136815F428600251F738DAD4FC38`
- Fantas ACAc 手机端 2.3.6（`com.fantas.aca.phone`，versionCode 20306）：[Fantas-ACA-Phone-2.3.6-arm64-v21.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.6-30/Fantas-ACA-Phone-2.3.6-arm64-v21.apk)
  - SHA-256：`1E58BEE6E671C1ED47AD46464B9AEEDD2AF865932342BC2D016D89C7B514AEAD`
- Fantas ACAx 平板端 3.1.13（`com.fantas.aca`，versionCode 30113）：[Fantas-ACA-3.1.13-arm64-v23.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v3.1.13-28/Fantas-ACA-3.1.13-arm64-v23.apk)
  - SHA-256：`36A199A9CA7A5D2D42314207A38755BC411CCC568EE7C7803FD2BEE488446CC9`
- Fantas ACAc 手机端 2.3.5（`com.fantas.aca.phone`，versionCode 20305）：[Fantas-ACA-Phone-2.3.5-arm64-v20.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.5-27/Fantas-ACA-Phone-2.3.5-arm64-v20.apk)
  - SHA-256：`A609E7E9D16D5E5966DE1C5A0EE6007C5C53849F887B70E1D6CDE20983F20D2E`
- Fantas ACAx 平板端 3.1.12（`com.fantas.aca`，versionCode 30112）：[Fantas-ACA-3.1.12-arm64-v22.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v3.1.12-26/Fantas-ACA-3.1.12-arm64-v22.apk)
  - SHA-256：`D65692F7554134185F0A05F08BE42A186235838F92040F5AB889B36076674A53`
- 平板端上一版 3.1.3（`com.fantas.aca`，versionCode 30103）：[Fantas-ACA-3.1.3-arm64-v21.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v3.1.3-23/Fantas-ACA-3.1.3-arm64-v21.apk)
  - SHA-256：`B1AA049F11148FC94BE00309DC2B3B3246995E41B6E8C42AFC030892F841AA90`
- Fantas ACAc 手机端 2.3.4（`com.fantas.aca.phone`，versionCode 20304）：[Fantas-ACA-Phone-2.3.4-arm64-v19.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.4-25/Fantas-ACA-Phone-2.3.4-arm64-v19.apk)
  - SHA-256：`6806D99AB76450A53EC8AB4714A95BBCBFE4671842A573B93EDAFBF422DFF436`
- 手机版上一版 2.3.3（`com.fantas.aca.phone`，versionCode 20303）：[Fantas-ACA-Phone-2.3.3-arm64-v18.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.3-24/Fantas-ACA-Phone-2.3.3-arm64-v18.apk)
  - SHA-256：`BAFEF41F862ED2B2717E8D6B471472FAAB17B860E405BD81A4DB3ADC952EF985`
- 手机版上一版 2.3.2（`com.fantas.aca.phone`，versionCode 20302）：[Fantas-ACA-Phone-2.3.2-arm64-v17.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.2-22/Fantas-ACA-Phone-2.3.2-arm64-v17.apk)
  - SHA-256：`93DFF45C17FE146B3BA31F0BA6863355B7DE7C986FDB8846D1CF6DE4C99137F9`
- 平板版历史 2.3.1（`com.fantas.aca`，versionCode 20301）：[Fantas-ACA-2.3.1-arm64-v20.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.1-21/Fantas-ACA-2.3.1-arm64-v20.apk)
  - SHA-256：`FB9AF5ED49233C5694005576170852271A2A8996398F2218F7BD4946C6A254C2`
- 手机版上一版 2.3.1（`com.fantas.aca.phone`，versionCode 20301）：[Fantas-ACA-Phone-2.3.1-arm64-v16.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.1-20/Fantas-ACA-Phone-2.3.1-arm64-v16.apk)
  - SHA-256：`E42F28D9F45A8014681E0B78C53043748BF85BBAAD42DEECFD5DF33A16E5D760`
- 平板版上一版 2.3.0（`com.fantas.aca`，versionCode 20300）：[Fantas-ACA-2.3.0-arm64-v19.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.0-19/Fantas-ACA-2.3.0-arm64-v19.apk)
  - SHA-256：`838EB29A23C5EC7D1DDA09CABBCAD0596BBA7212036975DAAA9CA3B3F44CE3A7`
- 手机版上一版 2.3.0（`com.fantas.aca.phone`，versionCode 20300）：[Fantas-ACA-Phone-2.3.0-arm64-v15.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.3.0-19/Fantas-ACA-Phone-2.3.0-arm64-v15.apk)
  - SHA-256：`5A03F46BD52EAFD805AE25417F3198442AF7D41903A39E70CE4B672287F82461`
- 平板版上一版 2.2.2（`com.fantas.aca`，versionCode 20202）：[Fantas-ACA-2.2.2-arm64-v18.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.2-18/Fantas-ACA-2.2.2-arm64-v18.apk)
  - SHA-256：`0F0B24E5E6E38FC9D0DC4EDFFB4F25C445F863B2CFF9DCDE193FC2590FE13FF3`
- 手机版上一版 2.2.2（`com.fantas.aca.phone`，versionCode 20202）：[Fantas-ACA-Phone-2.2.2-arm64-v14.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.2-18/Fantas-ACA-Phone-2.2.2-arm64-v14.apk)
  - SHA-256：`0FF051105485EF93F3D0696997B6D96B3C29A341BDE16F22B135EAAD0EEDD9C5`
- 平板版历史 2.2.1（`com.fantas.aca`，versionCode 20201）：[Fantas-ACA-2.2.1-arm64-v17.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.1-17/Fantas-ACA-2.2.1-arm64-v17.apk)
  - SHA-256：`65AFEF81118E64F4151BFE2BF8000E5BD7930373A1E38980B8262D8B5E9AB39A`
- 手机版历史 2.2.1（`com.fantas.aca.phone`，versionCode 20201）：[Fantas-ACA-Phone-2.2.1-arm64-v13.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.1-17/Fantas-ACA-Phone-2.2.1-arm64-v13.apk)
  - SHA-256：`9E5C5377FD9AFA30B78244AEDB7EFDB683067B320F6E1E1335A3E7FEF1852201`
- 平板版历史 2.2.0（`com.fantas.aca`，versionCode 20200）：[Fantas-ACA-2.2.0-arm64-v16.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.0-16/Fantas-ACA-2.2.0-arm64-v16.apk)
  - SHA-256：`06A13B14540D69F45B0002AF609F0A577AC6C54874EA45F543698881E30D37EB`
- 手机版历史 2.2.0（`com.fantas.aca.phone`，versionCode 20200）：[Fantas-ACA-Phone-2.2.0-arm64-v12.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.0-16/Fantas-ACA-Phone-2.2.0-arm64-v12.apk)
  - SHA-256：`0D8F0D62F3A62C1556151FF463A2A4249D4BA9557262782226C3BDC5100EA7D9`
- 平板版历史 2.1.9（`com.fantas.aca`，versionCode 20111）：[Fantas-ACA-2.1.9-arm64-v14.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.9-14/Fantas-ACA-2.1.9-arm64-v14.apk)
  - SHA-256：`FA57FDEEDB9852F8838D0E51B8976D364F331915C48F042438445E031D9E8517`
- 手机版历史 2.1.5（`com.fantas.aca.phone`，versionCode 20105）：[Fantas-ACA-Phone-2.1.5-arm64-v10.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.5-10/Fantas-ACA-Phone-2.1.5-arm64-v10.apk)
  - SHA-256：`96711CB233C4322331DAD82CAB93C3C4737B8211728F983F3ADA93AE70B5371F`
- 平板版历史 2.1.8（`com.fantas.aca`，versionCode 20108）：[Fantas-ACA-2.1.8-arm64-v13.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.8-13/Fantas-ACA-2.1.8-arm64-v13.apk)
  - SHA-256：`7CB080752896DA0518997447872B0CB7F86B97790C1D907299B05A3F54CF8E5A`
- 平板版历史 2.1.7（`com.fantas.aca`，versionCode 20107）：[Fantas-ACA-2.1.7-arm64-v12.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.7-12/Fantas-ACA-2.1.7-arm64-v12.apk)
  - SHA-256：`FDA1DF43BA852AAFFD19DAAE1BDE70FE348B94EED1B177CFE5AF2ED6324C702B`
- 平板版历史 2.1.0（`com.fantas.aca`，versionCode 20100）：[Fantas-ACA-2.1.0-arm64-v10.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.5-10/Fantas-ACA-2.1.0-arm64-v10.apk)
  - SHA-256：`0932EA287A636DB35F9B4B7DAE056B97EE3F2EB792F80EA0B94B6F2D3F103064`
- 签名 SHA-1：`cc536f3e22f2ae1baea1d605b3b30d45a58ed80f`

## 功能

### Fantas ACAx / ACAc 4.66.41 / 4.67.33（原生阅读器，当前版）

- **4.66.41 / 4.67.33 本版新增**：EPUB 排版修复与版式缓存失效修正（`CssRules.marginValues` 可空解析、`BodyProfile.isDeliberate` 收紧、异形段段后距回落；`ReaderDiskCache.CACHE_VERSION`→46795、`LAYOUT_RULES_VERSION`→46730、`layoutKey` 追加 `BuildConfig.VERSION_CODE`）；平板端累积 4.66.27–4.66.41：手写笔迹层与渲染优化（按页笔迹图层、统一渲染管线、缩放态瓦片、笔迹瓦片增量一致性）、手写参数记忆 `InkPrefs`、橡皮下限 1.6dp、笔尖上限 16dp、横竖屏切换保留阅读进度、PDF 横竖屏比例与选区词间空格、移除快速模型入口、选区金色区域与 1.6dp 细竖条手柄、低功耗与书写卡顿优化（120Hz 与超采样倍率不变）。手机端 `IS_PHONE` 下不显示手写笔迹，共享内核同步、正文与节电策略不变。

- **4.66.23 / 4.67.25 累积更新**：平板端手写状态下支持手指长按 0.5s 起选并拖动扩选（手写笔落笔与长按 0.5s 临时橡皮手势保持不变，手机端行为不变）；平板端放大镜按 `scaleX/scaleY + translation` 把逻辑画布坐标换算为 View 布局坐标后取景，并用四参数 `show(sx, sy, sx, cy)` 将源中心锁在手指位置、窗体紧邻手指正上方，修正此前取景偏上的问题；双端选区工具条移除最右「四角框框 / 视图（识图）」入口，由 6 项精简为 5 项（翻译 / 解释 / 高亮 / 复制 / 问 AI），AI 面板内其他视觉能力未改动。仅改 2 个源码文件（`NativeReaderView.kt`、`NativeReaderActivity.kt`），排版、手写内核、反色与解析链路零改动。

- **4.66.22 / 4.67.24 累积更新**：修复平板与手机端网页小窗在全局暗黑下不自反色的问题（`GlobalInvert.kt` 新增与 `InvertedLinearLayout` 同口径的 `InvertedFrameLayout`，在自身圆角内用 `WHITE / DIFFERENCE` 自反色一次；`WebFloatWindow.kt` 的小窗容器与平板最小化气泡改用它，手机模态遮罩补 `elevation = 1dp` 避免深色遮罩被反成浅灰）。经层级复核，深蓝悬浮工具栏（`dock.elevation = 8dp`）双端均位于反色层之上、配色正常，未改动；正文排版、解析链路与小窗原有拖动 / 缩放 / 最小化逻辑均不变。

- **4.66.21 / 4.67.23 累积更新（4.66.5–4.66.21 / 4.67.7–4.67.23）**：全局反色仅 Android 10+ 启用、应用内弹窗全部自绘、暗黑逻辑理顺并恢复半圆逐像素反色动效（消除白闪、内存缓存消除设置卡顿）、阅读页返回前台自动重装反色状态；深色模式悬浮工具栏改深蓝配色，进度百分比固定底部工具栏右缘上下居中，连续滚动不显示进度百分比；修复长按 0.5s 起选与拖动扩选在章内非首页失效的坐标问题，起选轻微震动，拖柄缩小，拖动时手指上方显示圆角矩形放大镜（取景正对遮挡行），工具条精简为 6 图标（移除「⋯」四项与「加入笔记」，双击单词查词与生词本保留）；系统返回手势在文件夹详情页与二级弹窗逐层退回主页，仅主页根视图弹退出提示；排序方式云同步自动切换；EPUB href 解码与加密明确提示、DOCX/PPTX 命名空间前缀归一化与 altChunk 兜底、编码识别 BOM 优先、AZW/AZW3 自研解析失败后新增 libmobi v0.12 原生兜底（LGPL-3.0，许可全文随包），PDF 与 CAJ 路径保持原有行为。

- **4.65.0 本版新增（4.50.0–4.65.0 累积）**：重构阅读页调整行距、段距、字距或上下左右间距时先同步排版并立即重绘当前页，后台再完成全书分页（字符锚点保持位置）；字宽缓存按需清理；页面留白画布支持四边 1:1 跟随拖动与默认左右各 7%；引用块统一 0.9 倍字号、弱化灰色、正常段前段后距与内边距；全格式正文统一对齐、首行缩进与标题层级，原书/重构均可用用户字体；手机四向间距下限放宽至顶部底部 -80dp、左右 -68dp；手写拆为不可变基线，旋转 / 改版式可无损复原并新增套索；连续滚动与缩放采用瓦片缓存和可见区裁剪；云同步按平板 / 手机自动区分手写与文档外观（API Key 与服务商配置不同步）；按文档记忆显示形态、打开进度与本地解析 / 分页缓存。
- **4.48.0 本版新增（4.42.3–4.48.0 累积）**：重构排版统一首行缩进 2 字、段落居左，新增字间距 / 行间距 / 段间距与屏幕顶部 / 底部（0–80dp）、左 / 右侧（0–68dp）间距调节；原文形态按出版方 CSS / Word 版式还原，全格式图片原位插入；手机恢复「原书版式 / 重构排版」文档形态切换（默认重构），平板默认原书版式并对未支持格式 toast 回退；正文字体与界面字体分开设置，字体选择改为横向滑动字体方块并移植旧版系统字体枚举（OPPO Sans、OnePlus Sans、鸿蒙、小米、思源等）与导入字体；文档设置悬浮窗圆角 26dp、「字体与字号」居中悬浮面板直接居中带过渡且高度自适应；手机底部工具栏改古籍羊皮暖白整宽胶囊（暖米色 2dp 粗边、24dp 图标、等间距），页数比例移至胶囊右上方；修复双指缩放后手写笔无法落笔、跨页书写接缝，橡皮擦新增随大小同步的灰色光标；PDF 位图缓存与渲染队列修复空白、白闪与缩放跳位；云同步进度条改为阶段化真实推进（整理清单与下载云端新书按文档 / 字节上报），退出阅读器进度上传完成 toast，手机新增本地回收站与删除同步。
- **原生阅读内核（4.0.0 起）**：Kotlin 自绘画布承载 PDF / Word（DOCX、DOC）/ PowerPoint / EPUB / CAJ / TXT / Markdown / HTML；连续滚动、双指缩放平移与跟手惯性、原始形态 / 重构形态按文档记忆切换、PDF 原书版式默认、PDF 文字层选字 / 跨页拖选 / 持久高亮、PDF 重构排版（双栏阅读序、标题层级、页眉页脚剔除）、后台按章排版与页缓存。
- **矢量手写（平板）**：钢笔 / 荧光笔 / 橡皮；Xournal++ 风格矢量轮廓（流线平滑、Catmull-Rom 样条、圆头笔帽、圆盘胶囊链并集，转折处无白缝不发方）；压感强度与稳定性可调、落笔即按压感决定粗细；荧光笔落笔实时直线、水平吸附、混合模式只垫底色不压暗字色、浓度与高饱和色板；整笔撤销、清空本页、跨页一笔与按页切分保存、重构 / 原始形态笔迹隔离存储；顶部悬浮手写工具栏复刻旧版（20dp 色板、粗细滑杆、细 / 中 / 粗预设、点按笔尖弹出设置）。
- **阅读与 AI**：外观面板（主题、电子墨水、字号、行距、段距、字距、页边距、字体、文本编码、界面字号缩放、文档进度）、目录 / 导读、AI 问答面板（多会话、自动上下文、联网搜索、模型切换、流式输出、停止生成、来源展开、原文依据跳页、收进笔记）、划词翻译 / 解释 / 追问 / 截图识图、笔记与高亮持久化、朗读。
- **系统能力**：OneDrive 云同步（增量分块、进度百分比与并行上传、删除墓碑、冲突合并）、全量备份导入导出、系统分享接收、PDF 导出、Word / PDF 与全格式封面识别、导入自动补封面、多候选封面手动选择、云同步不带封面、全屏沉浸与页面动效。

### 历史版本功能（3.1.20 / 2.3.13 及之前，仍可下载）

- **导入自动补封面、多款封面手动选择与云同步不带封面（3.1.20 / 2.3.13）**：书籍导入后先在本地解析内嵌封面；无内嵌封面时按豆瓣读书 → Bing 图片 → Open Library 自动联网检索并下载封面，单次总预算 9 秒、统一裁为 540×720，无需手动确认且不常驻。书架文档卡片右下角三点菜单新增「搜索封面」，一次最多返回 6 款去重候选封面，点选即写为自选封面并可随时取消重试。OneDrive 云同步的 manifest / state 不包含封面，封面仅保存在本机封面表；迁移到新设备后可点击文档三点菜单「搜索封面」主动二次选择。原生新增 `doc:apply-cover` 桥接，图片下载放宽到公网 HTTPS 并校验重定向与内网地址。
- **全格式文档封面识别（手机端 2.3.11）**：书架为全部支持格式自动识别 / 生成封面：EPUB 按 EPUB3 `cover-image`、EPUB2 `meta name="cover"`、`guide` 封面页、封面文件名候选图、spine 首章封面页与 manifest 竖版图依次识别，纯文字 EPUB 按书名、作者与简介排版；PPTX 取内嵌缩略图或第一页图片，无图时按第一页标题排版；Markdown / TXT 取正文标题与摘要排版；PDF / DOCX 识别失败回退排版封面；DOC / PPT / CAJ 生成带格式配色的标题排版封面；旧文档在书架加载时自动补齐并缓存；原生 EPUB 导入封面改存为 `auto-` 自动封面前缀。
- **阅读手势、字体、首行缩进与 PDF 界面切换（3.1.18 / 2.3.10）**：修复非 PDF 文档左右翻页模式单指滑动失效——流式阅读器不再把横向手势交给 WebView 抢占，改由阅读器统一处理；阅读页外观面板新增正文字体选择（双端）；除 Word（DOCX / DOC）与 PDF 外，所有重排文档正文段落首行缩进 2em，标题、列表项、引用、图注、章节标签与列表类段落不缩进；PDF 文档工具栏新增「重构界面 / 原生页面」分段开关，平板默认原生页面、重构界面为流式阅读视图（手写保留原生页面），手机默认重构界面、可切回原生页面；OneDrive 云同步新增上传进度百分比与并行上传（3.1.17 / 2.3.9 累积）。
- **云同步 OneDrive 单快照覆盖并同步删除（3.1.16 / 2.3.8，修复 3.1.15 / 2.3.7 的 `Invalid request`）**：书架左上角「设置 → 云同步」；通过 Microsoft Graph 读写当前登录 Microsoft 账号的 OneDrive 应用专用文件夹（`Apps/Fantas ACA`，scope `Files.ReadWrite.AppFolder`），先 `GET /me/drive/special/approot` 取 item id，之后元数据、上传下载、创建文件夹与上传会话统一走 `/me/drive/items/{id}`，避免个人 OneDrive 对 `special/approot:/...:/content` 返回 400 `invalidRequest`；设备码登录，无需在 App 内输入 Microsoft 密码；云端只保留 `state.json` 全量索引、当前文档 manifest 与按内容哈希命名的原文件，覆盖更新不保留历史版本，`state.json` 使用 ETag 条件写入并在 412/409 时重新合并重试；删除本地文档写入待删除队列并同步写云端删除标记，其他已登录设备下次同步检测到删除标记后删除本地已同步文档，同步结束清理未引用旧文件与旧 manifest（`permanentDelete` 失败回退普通 `DELETE`）；Graph 错误信息带操作阶段；旧 Neon 云同步数据不自动迁移；手机端只读显示手写，不提供手写编辑。
- **PDF 双指缩放与单指平移重构（平板端 Fantas ACAx 3.1.12）**：双指按下后将当前可见页的 PDF 页面画布与手写矢量笔迹（钢笔 + 荧光笔 darken 混合）烘焙为同一张单层快照位图，缩放期间只变换这一张纹理，正文与笔迹同一坐标系、不重载不闪白；快照几何在异步 SVG 解码前一次性同步采集，修复快速缩放时手写笔迹移位 / 错位；页面窄于屏宽时预览阶段始终水平居中，放大超过屏宽后无缝进入自由平移；离屏页保留已渲染位图，阅读态与手写态共用同一双指手势内核，进入手写不再触发笔迹异步重读。
- Xournal 矢量手写内核（平板正式版 Fantas ACAx 3.1.3 起）：平板正式版全面升级为 Xournal++ 风格 SVG 矢量手写，放大依然清晰；阅读态与手写态 PDF 页面零间隙衔接，页间区域可写并跨入相邻页；同一笔跨 PDF 页连续拼接与跨页撤销；修复跨页断笔收锋；像素橡皮与整笔橡皮支持跨页擦除与撤销；修正落笔与运笔实时笔迹显示延迟，手写层改为增量渲染；保留微信拉起、系统分享、Word 修复、导出 PDF、暗色反色与网页小窗。手机版 2.3.3 清理旧手写死代码，见下条。
- **手机版阅读页 Compose 分页重构与界面整理（2.3.4）**：epub / Word / PDF 阅读页改用 Jetpack Compose 原生 `HorizontalPager` 分页（`ComposePagerContract.kt` + `ComposePagerHostImpl.kt`），每页静态 WebView 透明叠加在 Compose 纸色底上，React 主 WebView 只保留顶栏 / 底栏 / 弹层；原生横滑手势经 `ComposeAwareFrameLayout` 直接驱动 pager，修复此前左右滑动失效、点击侧边翻页文字白闪 / 闪现加载与滑动文字闪烁；页面预热当前页 ±1，保留当前 ±2；删除「外观 → 翻页方式」入口与全部仿真翻页实现（`pageTurn.ts`、3D `rotateY`、阴影层与 `phonePdfSim*` 样式），仅保留左右平滑滑动；手机底部悬浮工具栏改为 62px 高、`border-radius: 999px` 大圆角、实色羊皮纸米白 `#fbf6ea` 胶囊，上移 6px 并加宽至近满屏宽度以完全遮住右下页码，内部图标不变；平板端不受影响。版本号 2.3.3 → 2.3.4（build 19 / versionCode 20304），APK 因 Compose 运行时增至 12,123,145 字节，权限与数据表不变。
- 手机版旧手写死代码清理（2.3.3）：解除 2.3.2 的前端冻结，`vite.phone.config.ts` 用 `stripTabletHandwriting` 插件把共享 `MobileReader` / `MobilePdfReader` 中的 `MobileFlowReader`、`InkToolbar`、`InkLayer`、`inkSettings`、`inkTextSelection` 替换为 `src/phone/stubs/` 桩，并用 PostCSS 删除 `.mb-ink-*` 等手写样式；`nativeBridge` 的 `__FANTAS_INK__` 桥接与手写事件在手机端构建时剔除。`assets/www` 309 个文件、15,242,423 字节（较 2.3.2 减少 46,596），主 JS 2,966,596 字节、CSS 164,470 字节；JS/CSS 中 `xournal`、`crossPage`、`mb-ink-`、`fantas:ink-preferences:v1` 等特征为 0。原生层保留微信检测与三级拉起修复；手机端仍不提供手写功能。
- 微信拉起修复（2.3.1 平板正式版、2.3.1 / 2.3.2 / 2.3.3 手机版）：`AndroidManifest.xml` 增加 `<queries>` 声明 `com.tencent.mm`（Android 11+ 包可见性，无需「应用列表」/ `QUERY_ALL_PACKAGES` 权限，不读取其它应用），`app:open-wechat` 依次尝试启动入口、桌面入口查询与显式 `com.tencent.mm.ui.LauncherUI`，解决点「打开微信」误报未安装。手机端不提供手写功能（手写批注入口只在平板版显示）。平板正式版 2.3.1 仅原生层改动，前端 `assets/www` 与 2.3.0 逐字节一致（仍为 2.3.0 连续手写内核，不含 Xournal 试验内核；自 3.1.3 起平板正式版已全面换用现行 Xournal 内核）；手机版 2.3.2 前端冻结为 2.3.0 手机版资产（309 个文件逐条一致，不含 Xournal 共存内核代码），仅重打原生壳；手机版 2.3.3 改为隔离构建，彻底移除旧手写层 / 工具栏 / 样式 / 桥接。说明：手机版 2.3.1 曾由已含 Xournal 内核的现行源码重编，包内带入了未启用的共存版内核代码（手写入口被编译开关隐藏，无功能影响），2.3.2 已清理；其余功能均与 2.3.0 一致。
- Word 阅读三项修复（2.3.0）：①书架自动封面先取正文首张竖图、再取 DOCX 内嵌缩略图、最后用标题 + 摘要排版封面，空白 / 纯色图直接跳过，已缓存的旧空白 Word 封面自动重新生成；②Word 等流式文档改用与 PDF 相同的字符级自绘选区（长按 320ms 或鼠标拖动超 10px 起选、逐字扩展、两端手柄拖拽、黄色逐行长框），抬手后再显示悬浮工具栏，翻译 / 解释 / 高亮 / 复制 / 记笔记 / 追问均可点击，原生选区与长按菜单已禁用，手写笔停顿 0.5 秒选字保留；③流式文档取消 1024px 分块，整篇共用单一连续逻辑画布（按视口附近窗口分配像素），跨页 / 跨块连续书写不再被截断，旧分块笔迹自动迁移。
- 导出为 PDF 与阅读体验（2.2.3）：卡片菜单「导出为 PDF」把笔记页 + 每页正文与手写逐页合成单个 PDF 存入系统下载目录；手写工具栏显示实时阅读进度百分比；手写态下打开 AI 问答不再退出手写模式，问答以悬浮卡片盖在手写层上；问答 / 笔记面板铺满屏宽；长按分组名称原地弹出排序浮层（按首字母 / 自定义排序），自定义排序可拖动卡片。
- 系统分享接收与微信导入（2.2.5）：任意应用通过系统分享（单文件 / 多文件合并转发）或「用其他应用打开」发送支持的文档都会导入书架并自动打开，冷启动亦可接续；加号导入菜单新增「从微信聊天记录导入」入口与三步引导面板，面板内可「打开微信」，本应用不读取微信数据库或聊天内容。
- 手机版网页小窗改为居中模态（2.2.2）：点工具栏地球图标 → 确认地址 → 窗口在屏幕中央弹出，整屏半透明遮罩，点窗口以外或返回键即关闭；不再出现边缘悬浮小图标，工具栏也无「—」最小化按钮，内部布局（标题栏 + 网页缩放条 + 网页区）与平板同构。平板版保持可拖动 / 可缩放 / 可最小化的原小窗。
- 思维导图入口两版齐备且按文档记忆（2.2.1）：手机版阅读页底部胶囊新增与平板一致的地球按钮，点开即「网页小窗」面板；地址按每篇文档独立记住（`fantas:webfloat:url:<文档 id>`），填过的文档下次自动填好、没填过的为空，切换文档不串用，旧的全应用单条地址不再读写。
- 暗色模式全量反色（平板 + 手机 2.2.0）：深色开关一次性覆盖工具栏背景、图标、手写笔盒芯片与滑杆、侧边抽屉、PDF 页面与全部文档封面（含用户自选照片封面）；PDF 位图按亮度翻转、色相回正反色，手写笔迹层不参与反色。深浅色切换以最后点击位置为圆心做圆形扩散（520ms），系统「减少动态效果」或低版本 WebView 自动退化为瞬时切换。
- 封面持久缓存（平板 + 手机 2.2.0）：Word / PDF 封面生成后写入本地书库，进入书架直接复用、不再重复渲染；删除文档或卸载应用时才清除。
- 网页小窗自适应缩放（平板版 2.1.9，手机版 2.1.9 起同步）：小窗顶部缩放条（− / 滑块 / + / 百分比 / 适应窗口宽度，30%–200%），通过重写 viewport 让页面按窗口宽度重新排版，文字与节点随缩放重排并始终铺满小窗；最小化按钮为白色大圆角卡片与绿色思维导图图标。
- 网页小窗（2.1.8 平板入口，2.2.1 手机入口）：文档阅读页工具栏提供「网页小窗」，可输入在线网址或选择本地单文件 HTML 思维导图，以应用内悬浮 WebView 显示；支持拖动、调整大小、最小化为悬浮球再恢复，返回键优先网页后退 / 收起，退出文档自动关闭。
- 全格式翻页与 Word 封面（平板版 2.1.7）：所有文档格式默认连续滚动，文档内「外观」统一提供「连续滚动 / 左右翻页」；Word（DOCX / DOC）书架自动识别并加载封面（内嵌缩略图、正文竖版首图或标题排版封面）。
- 联网检索（平板版 2.1.6）：仅以问题关键句检索，多引擎主备链，按指代关系智能并入选中文段；默认关闭深度思考，检索失败时向模型注入说明，避免误称无联网工具。
- 双版本：手机版锁定竖屏，主打微信读书式固定分页精读——PDF 文本层重排（可切换原版）、Jetpack Compose 原生左右平滑滑动（2.3.4 起移除仿真翻页）、3.2 秒阅读自动全屏、PDF 重排缓存、长按选字抬手后显示工具栏、同章节连续跟手滑动；平板版保留完整手写笔批注与自由旋转。
- 阅读与批注：支持 PDF / Word / PowerPoint / EPUB / CAJ / TXT / Markdown / HTML；平板版提供钢笔、荧光笔、橡皮、压感与整笔/像素擦除、撤销、手写工具栏（全尺寸滑杆 + 细/中/粗预设）；两版均支持字符级选区、高亮、AI 追问、笔记与阅读日历。
- 书库与系统：书架封面按设备与方向自适应；居中双层悬浮导航与弹簧弹窗；主题、纸色、深色反色与字体设置；全量备份导出/恢复；文档快捷导出；GPU 双指缩放预览；API 密钥持久化。

## 安装

Android 8.0（API 26）及以上。Fantas ACAx 平板端（`com.fantas.acax`）与 Fantas ACAc 手机端（`com.fantas.acac`）包名不同、独立沙箱，可同时安装，也可与旧版 3.1.20 / 2.3.13（`com.fantas.aca` / `com.fantas.aca.phone`）共存。4.41.0 为原生阅读器新线首个三地公开版本，4.42.2、4.48.0、4.49.0、4.65.0、4.66.4 / 4.67.6、4.66.21 / 4.67.23、4.66.22 / 4.67.24 、4.66.26 / 4.67.25 与 4.66.41 / 4.67.33 均与其同包名同签名、可直接覆盖安装保留数据；与旧版 3.1.x / 2.3.x 包名不同，**不能覆盖安装、不会自动继承旧数据**；迁移旧数据请在旧版导出全量备份，再在新版导入，并重新登录 OneDrive / 配置 API Key。应用图标与签名与历史包一致（证书 SHA-1 `cc536f3e22f2ae1baea1d605b3b30d45a58ed80f`），minSdk 26 / targetSdk 35。两个新包均为 ARM 架构（arm64-v8a / armeabi-v7a）。

## 文档

完整接手资料、问题与解决方案总表、构建手册见本地 `D:/AI/Fantas_design/Fantas ACA/`，不在公开仓库中分发。
