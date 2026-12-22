# Fantas ACA · 接手入口

先读 [公共项目整理规范](https://github.com/achikko111/Fantas-ACA) 与 [三地同发规程](https://github.com/achikko111/Fantas-ACA)。

- 类型：Android WebView 应用（React + TypeScript + Vite 前端，Kotlin 原生壳）。
- 活工程：`D:/AI/Platform/Working_area/Wb_area/2026-12-17-15-02-30/moonbeam-ink`（不在本目录内，路径写死在此）。
- 接手摘要：`00_START_HERE/00_START_HERE.md`；问题与解决方案总表：`03_DevLogs/01_问题与解决方案总表.md`。
- 当前版本：手机版 2.1.5（versionCode 20105，包名 `com.fantas.aca.phone`，标签 `Fantas ACA 手机版`）；平板版 2.1.9（versionCode 20111，包名 `com.fantas.aca`，标签 `Fantas ACA`）。
- 交付产物：手机版 `Fantas-ACA-Phone-2.1.5-arm64-v10.apk`、平板版 `Fantas-ACA-2.1.9-arm64-v14.apk`，SHA-256 见下方与 `07_Releases/SHA256SUMS.txt`。
- 构建：`node scripts/build-android.mjs --target=phone`（手机版）或 `--target=tablet`（平板版）；也可用 `npx vite build --config vite.phone.config.ts` / `vite.mobile.config.ts` 后再交给 Gradle。
- 质量门：`npm run typecheck`；`node tests/smoke.mjs`（83 项）；`apksigner verify --verbose`。
- 未验证项：真实压感笔书写与笔锋、OPPO Pencil 2 侧键撤销、CAJ 实文件转换、跨版本全量恢复、部分机型系统栏与手势返回细节尚未真机复测；手机版 2.1.5 与平板版 2.1.0 已完成 Android 模拟器检查，平板版 2.1.9、2.1.8、2.1.7 尚未完成真机全项复测，不得写成真机已验证。
- 隐私红线：真实凭据、token、Cookie、密钥库、含令牌日志不进本目录的公开副本，不上传 GitHub 或网站。


## 下载

- 当前版本：2.1.9（平板版，build 14，Tag `v2.1.9-14`）
- 平板版 2.1.9（`com.fantas.aca`，versionCode 20111）：[Fantas-ACA-2.1.9-arm64-v14.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.9-14/Fantas-ACA-2.1.9-arm64-v14.apk)
  - SHA-256：`FA57FDEEDB9852F8838D0E51B8976D364F331915C48F042438445E031D9E8517`
- 平板版历史 2.1.8（`com.fantas.aca`，versionCode 20108）：[Fantas-ACA-2.1.8-arm64-v13.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.8-13/Fantas-ACA-2.1.8-arm64-v13.apk)
  - SHA-256：`7CB080752896DA0518997447872B0CB7F86B97790C1D907299B05A3F54CF8E5A`
- 平板版历史 2.1.7（`com.fantas.aca`，versionCode 20107）：[Fantas-ACA-2.1.7-arm64-v12.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.7-12/Fantas-ACA-2.1.7-arm64-v12.apk)
  - SHA-256：`FDA1DF43BA852AAFFD19DAAE1BDE70FE348B94EED1B177CFE5AF2ED6324C702B`
- 手机版 2.1.5（`com.fantas.aca.phone`，versionCode 20105，仍可下载）：[Fantas-ACA-Phone-2.1.5-arm64-v10.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.5-10/Fantas-ACA-Phone-2.1.5-arm64-v10.apk)
  - SHA-256：`96711CB233C4322331DAD82CAB93C3C4737B8211728F983F3ADA93AE70B5371F`
- 平板版历史 2.1.0（`com.fantas.aca`，versionCode 20100）：[Fantas-ACA-2.1.0-arm64-v10.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.1.5-10/Fantas-ACA-2.1.0-arm64-v10.apk)
- 签名 SHA-1：`cc536f3e22f2ae1baea1d605b3b30d45a58ed80f`

## 功能

- 网页小窗自适应缩放（平板版 2.1.9）：小窗顶部新增缩放条（− / 滑块 / + / 百分比 / 适应窗口宽度，30%–200%），通过重写 viewport 让页面按窗口宽度重新排版，文字与节点随缩放重排并始终铺满小窗；最小化按钮改为白色大圆角卡片与绿色思维导图图标。
- 网页小窗（平板版 2.1.8）：文档阅读页工具栏提供「网页小窗」，可输入在线网址或选择本地单文件 HTML 思维导图，以应用内悬浮 WebView 显示；支持拖动、调整大小、最小化为悬浮球再恢复，返回键优先网页后退 / 收起，退出文档自动关闭。
- 全格式翻页与 Word 封面（平板版 2.1.7）：所有文档格式默认连续滚动，文档内「外观」统一提供「连续滚动 / 左右翻页」；Word（DOCX / DOC）书架自动识别并加载封面（内嵌缩略图、正文竖版首图或标题排版封面）。
- 联网检索（平板版 2.1.6）：仅以问题关键句检索，多引擎主备链，按指代关系智能并入选中文段；默认关闭深度思考，检索失败时向模型注入说明，避免误称无联网工具。
- 双版本：手机版锁定竖屏，主打微信读书式固定分页精读——PDF 文本层重排（可切换原版）、仿真翻页与左右滑动、3.2 秒阅读自动全屏、PDF 重排缓存、长按选字抬手后显示工具栏、同章节连续跟手滑动；平板版保留完整手写笔批注与自由旋转。
- 阅读与批注：支持 PDF / Word / PowerPoint / EPUB / CAJ / TXT / Markdown / HTML；平板版提供钢笔、荧光笔、橡皮、压感与整笔/像素擦除、撤销、手写工具栏（全尺寸滑杆 + 细/中/粗预设）；两版均支持字符级选区、高亮、AI 追问、笔记与阅读日历。
- 书库与系统：书架封面按设备与方向自适应；居中双层悬浮导航与弹簧弹窗；主题、纸色、深色反色与字体设置；全量备份导出/恢复；文档快捷导出；GPU 双指缩放预览；API 密钥持久化。

## 安装

Android 8.0（API 26）及以上，使用系统 Android System WebView。手机版与平板版包名不同、独立沙箱，可同时安装。平板版与全部历史平板版同包名同签名，可直接覆盖安装（含 2.1.8 → 2.1.9）；手机版为独立新包，旧版书库与设置可通过应用内全量备份导出后再导入。

## 文档

完整接手资料、问题与解决方案总表、构建手册见本地 `D:/AI/Fantas_design/Fantas ACA/`，不在公开仓库中分发。