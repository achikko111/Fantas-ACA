# Fantas ACA · 接手入口

先读 [公共项目整理规范](https://github.com/achikko111/Fantas-ACA) 与 [三地同发规程](https://github.com/achikko111/Fantas-ACA)。

- 类型：Android WebView 应用（React + TypeScript + Vite 前端，Kotlin 原生壳）。
- 活工程：`D:/AI/Platform/Working_area/Wb_area/2026-12-17-15-02-30/moonbeam-ink`（不在本目录内，路径写死在此）。
- 接手摘要：`00_START_HERE/00_START_HERE.md`；问题与解决方案总表：`03_DevLogs/01_问题与解决方案总表.md`。
- 当前版本：1.8.0，versionCode 10800，包名 `com.moonbeam.reader.ink`，标签 `Fantas ACA`。
- 交付产物：`07_Releases/flutter_arm64/Fantas-ACA-1.8.0-arm64-v1.apk`，SHA-256 见 `07_Releases/SHA256SUMS.txt`。
- 构建：先 `npx vite build --config vite.mobile.config.ts --outDir <独立资源目录>`，再用 `MOONBEAM_ASSETS_DIR` 指向该目录跑 Gradle `:app:assembleRelease`。详见 `05_Build/03_环境与构建手册.md`。
- 质量门：`tsc --noEmit -p tsconfig.mobile.json`；`node --test tests/smoke.mjs`；`apksigner verify --verbose`。
- 未验证项：真机手写手感、OPPO Pencil 2 侧键撤销、CAJ 转换、全量备份恢复跨版本覆盖；均需真机复测，不得写成已验证。
- 隐私红线：真实凭据、token、Cookie、密钥库、含令牌日志不进本目录的公开副本，不上传 GitHub 或网站。


## 下载

- 当前版本：1.8.0（versionCode 10800）
- 安装包：[Fantas-ACA-1.8.0-arm64-v1.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v1.8.0-1/Fantas-ACA-1.8.0-arm64-v1.apk)
- SHA-256：`3600891720d1590a7b7ba7e0199abc624f55ad12792eead9589bcdbd7a387ded`
- 签名 SHA-1：`cc536f3e22f2ae1baea1d605b3b30d45a58ed80f`

## 功能

- 十种文档格式：PDF / Word（DOC、DOCX）/ PowerPoint（PPT、PPTX）/ EPUB / CAJ / TXT / Markdown / HTML，全部支持手写笔。
- 手写：钢笔、荧光笔、橡皮；真压感、笔锋、直线与曲线、按压橡皮、整笔与像素擦除、撤销、参数记忆。
- 阅读：WPS 式字符级选区、逐行长方形高亮、AI 追问、笔记、阅读日历。
- 系统：全屏沉浸、主题与纸色设置、全量备份恢复、插件系统。

## 安装

Android 8.0（API 26）及以上，arm64-v8a / armeabi-v7a。包名 `com.moonbeam.reader.ink`，可与 MoonBeam 官方版共存，也可直接覆盖本项目的旧版。

## 文档

完整接手资料、问题与解决方案总表、构建手册见本地 `D:/AI/Fantas_design/Fantas ACA/`，不在公开仓库中分发。
