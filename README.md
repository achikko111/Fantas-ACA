# Fantas ACA · 接手入口

先读 [公共项目整理规范](https://github.com/achikko111/Fantas-ACA) 与 [三地同发规程](https://github.com/achikko111/Fantas-ACA)。

- 类型：Android WebView 应用（React + TypeScript + Vite 前端，Kotlin 原生壳）。
- 活工程：`D:/AI/Platform/Working_area/Wb_area/2026-12-17-15-02-30/moonbeam-ink`（不在本目录内，路径写死在此）。
- 接手摘要：`00_START_HERE/00_START_HERE.md`；问题与解决方案总表：`03_DevLogs/01_问题与解决方案总表.md`。
- 当前版本：1.10.7，versionCode 11007，包名 `com.moonbeam.reader.ink`，标签 `Fantas ACA`。
- 交付产物：`07_Releases/flutter_arm64/Fantas-ACA-1.10.7-arm64-v9.apk`，SHA-256 见 `07_Releases/SHA256SUMS.txt`。
- 构建：先 `npx vite build --config vite.mobile.config.ts --outDir <独立资源目录>`，再用 `MOONBEAM_ASSETS_DIR` 指向该目录跑 Gradle `:app:assembleRelease`。详见 `05_Build/03_环境与构建手册.md`。
- 质量门：`tsc --noEmit -p tsconfig.mobile.json`；`node --test tests/smoke.mjs`；`apksigner verify --verbose`。
- 未验证项：真机手写手感、OPPO Pencil 2 侧键撤销、CAJ 转换；1.10.7 的手机竖屏锁定与 3 列观感、平板竖屏 4 列与横屏 6 列观感、平板旋转不重载；1.10.6 的手写垃圾桶删除确认悬浮窗与长按重开选项、清空后下一轮手写撤销恢复、旧库 v7→v8 升级读写、笔记页三段排序、正文单击与全屏按钮分离；1.10.4 的正文角标显示与点击、PDF 灰色荧光位置、快捷导出分享面板与剪贴板写入、首页 6 列观感、Bing 摘要解码、恢复校验；1.9.1–1.9.3 的沉浸胶囊、深色反色、联网搜索、大页数 PDF 内存表现、手动笔记与笔记分组、全量导入确认弹窗与原子恢复均未真机复测，不得写成已验证。
- 隐私红线：真实凭据、token、Cookie、密钥库、含令牌日志不进本目录的公开副本，不上传 GitHub 或网站。


## 下载

- 当前版本：1.10.7（versionCode 11007）
- 安装包：[Fantas-ACA-1.10.7-arm64-v9.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v1.10.7-9/Fantas-ACA-1.10.7-arm64-v9.apk)
- SHA-256：`2e26dc12c1ef0d24d24d9b5dd5a20099520ae697f6d2dfeda3b927707edbe86c`
- 签名 SHA-1：`cc536f3e22f2ae1baea1d605b3b30d45a58ed80f`

## 功能

- 十种文档格式：PDF / Word（DOC、DOCX）/ PowerPoint（PPT、PPTX）/ EPUB / CAJ / TXT / Markdown / HTML，全部支持手写笔。
- 手写：钢笔、荧光笔、橡皮；真压感、笔锋、直线与曲线、按压橡皮、整笔与像素擦除、撤销、参数记忆；垃圾桶删除前可弹出悬浮窗确认，清空为可跨轮次撤销的软删除。
- 阅读：WPS 式字符级选区、逐行长方形高亮、AI 追问、笔记（支持手动添加文本与图片，按手动 / 问答 / 高亮分组展示）、正文笔记角标（笔 / 文 / 问）与 PDF 灰色荧光标注、阅读日历。
- 系统：全屏沉浸（左上角胶囊显示阅读百分比 + AI 问答 + 退出全屏；正文单击切换上下工具栏，与全屏按钮独立）、主题与纸色设置、深色模式文档反色、文档快捷导出（仅本体文件 + 系统分享 + 剪贴板提示词）、全量备份恢复、插件系统；书架封面手机竖屏 3 列 / 平板竖屏 4 列 / 平板横屏 6 列，手机锁定竖屏。

## 安装

Android 8.0（API 26）及以上，arm64-v8a / armeabi-v7a。包名 `com.moonbeam.reader.ink`，可与 MoonBeam 官方版共存，也可直接覆盖本项目的旧版。

## 文档

完整接手资料、问题与解决方案总表、构建手册见本地 `D:/AI/Fantas_design/Fantas ACA/`，不在公开仓库中分发。
