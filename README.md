# Fantas ACA · 接手入口

先读 [公共项目整理规范](https://github.com/achikko111/Fantas-ACA) 与 [三地同发规程](https://github.com/achikko111/Fantas-ACA)。

- 类型：Android WebView 应用（React + TypeScript + Vite 前端，Kotlin 原生壳）。
- 活工程：`D:/AI/Platform/Working_area/Wb_area/2026-12-17-15-02-30/moonbeam-ink`（不在本目录内，路径写死在此）。
- 接手摘要：`00_START_HERE/00_START_HERE.md`；问题与解决方案总表：`03_DevLogs/01_问题与解决方案总表.md`。
- 当前版本：平板版 2.2.2（versionCode 20202、build 18，包名 `com.fantas.aca`，标签 `Fantas ACA`）；手机版 2.2.2（versionCode 20202、build 14，包名 `com.fantas.aca.phone`，标签 `Fantas ACA 手机版`）。
- 交付产物：平板版 `Fantas-ACA-2.2.2-arm64-v18.apk`、手机版 `Fantas-ACA-Phone-2.2.2-arm64-v14.apk`，SHA-256 见下方。
- 构建：`node scripts/build-android.mjs --target=phone`（手机版）或 `--target=tablet`（平板版）；也可用 `npx vite build --config vite.phone.config.ts` / `vite.mobile.config.ts` 后再交给 Gradle。
- 质量门：`npm run typecheck`；`node tests/smoke.mjs`（86 项，83 通过，3 条为既有历史失败）；`apksigner verify --verbose`。
- 未验证项：2.2.2 手机模态小窗已端到端复测（居中、遮罩、点窗口外关闭、返回键关闭、无残留悬浮球），平板只做回归（可拖动小窗与最小化图标仍在）；手机横屏 / 折叠屏内屏的模态宽高、手机覆盖升级安装、2.2.1 遗留的「选择本地 HTML」窄屏取文件流程未目视验收；2.2.0 遗留的 Word（DOCX / DOC）封面真机目视、圆形扩散低端流畅度、PDF 彩色扫描件反色观感仍未复核；真实压感笔书写与笔锋、OPPO Pencil 2 侧键撤销、CAJ 实文件转换、跨版本全量恢复、部分机型系统栏与手势返回细节仍未真机复测，不得写成真机已验证。
- 隐私红线：真实凭据、token、Cookie、密钥库、含令牌日志不进本目录的公开副本，不上传 GitHub 或网站。


## 下载

- 当前版本：2.2.2（平板版 build 18 / 手机版 build 14，Tag `v2.2.2-18`）
- 平板版 2.2.2（`com.fantas.aca`，versionCode 20202）：[Fantas-ACA-2.2.2-arm64-v18.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.2-18/Fantas-ACA-2.2.2-arm64-v18.apk)
  - SHA-256：`0F0B24E5E6E38FC9D0DC4EDFFB4F25C445F863B2CFF9DCDE193FC2590FE13FF3`
- 手机版 2.2.2（`com.fantas.aca.phone`，versionCode 20202）：[Fantas-ACA-Phone-2.2.2-arm64-v14.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.2-18/Fantas-ACA-Phone-2.2.2-arm64-v14.apk)
  - SHA-256：`0FF051105485EF93F3D0696997B6D96B3C29A341BDE16F22B135EAAD0EEDD9C5`
- 平板版上一版 2.2.1（`com.fantas.aca`，versionCode 20201）：[Fantas-ACA-2.2.1-arm64-v17.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.1-17/Fantas-ACA-2.2.1-arm64-v17.apk)
  - SHA-256：`65AFEF81118E64F4151BFE2BF8000E5BD7930373A1E38980B8262D8B5E9AB39A`
- 手机版上一版 2.2.1（`com.fantas.aca.phone`，versionCode 20201）：[Fantas-ACA-Phone-2.2.1-arm64-v13.apk](https://github.com/achikko111/Fantas-ACA/releases/download/v2.2.1-17/Fantas-ACA-Phone-2.2.1-arm64-v13.apk)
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

- 手机版网页小窗改为居中模态（2.2.2）：点工具栏地球图标 → 确认地址 → 窗口在屏幕中央弹出，整屏半透明遮罩，点窗口以外或返回键即关闭；不再出现边缘悬浮小图标，工具栏也无「—」最小化按钮，内部布局（标题栏 + 网页缩放条 + 网页区）与平板同构。平板版保持可拖动 / 可缩放 / 可最小化的原小窗。
- 思维导图入口两版齐备且按文档记忆（2.2.1）：手机版阅读页底部胶囊新增与平板一致的地球按钮，点开即「网页小窗」面板；地址按每篇文档独立记住（`fantas:webfloat:url:<文档 id>`），填过的文档下次自动填好、没填过的为空，切换文档不串用，旧的全应用单条地址不再读写。
- 暗色模式全量反色（平板 + 手机 2.2.0）：深色开关一次性覆盖工具栏背景、图标、手写笔盒芯片与滑杆、侧边抽屉、PDF 页面与全部文档封面（含用户自选照片封面）；PDF 位图按亮度翻转、色相回正反色，手写笔迹层不参与反色。深浅色切换以最后点击位置为圆心做圆形扩散（520ms），系统「减少动态效果」或低版本 WebView 自动退化为瞬时切换。
- 封面持久缓存（平板 + 手机 2.2.0）：Word / PDF 封面生成后写入本地书库，进入书架直接复用、不再重复渲染；删除文档或卸载应用时才清除。
- 网页小窗自适应缩放（平板版 2.1.9，手机版 2.1.9 起同步）：小窗顶部缩放条（− / 滑块 / + / 百分比 / 适应窗口宽度，30%–200%），通过重写 viewport 让页面按窗口宽度重新排版，文字与节点随缩放重排并始终铺满小窗；最小化按钮为白色大圆角卡片与绿色思维导图图标。
- 网页小窗（2.1.8 平板入口，2.2.1 手机入口）：文档阅读页工具栏提供「网页小窗」，可输入在线网址或选择本地单文件 HTML 思维导图，以应用内悬浮 WebView 显示；支持拖动、调整大小、最小化为悬浮球再恢复，返回键优先网页后退 / 收起，退出文档自动关闭。
- 全格式翻页与 Word 封面（平板版 2.1.7）：所有文档格式默认连续滚动，文档内「外观」统一提供「连续滚动 / 左右翻页」；Word（DOCX / DOC）书架自动识别并加载封面（内嵌缩略图、正文竖版首图或标题排版封面）。
- 联网检索（平板版 2.1.6）：仅以问题关键句检索，多引擎主备链，按指代关系智能并入选中文段；默认关闭深度思考，检索失败时向模型注入说明，避免误称无联网工具。
- 双版本：手机版锁定竖屏，主打微信读书式固定分页精读——PDF 文本层重排（可切换原版）、仿真翻页与左右滑动、3.2 秒阅读自动全屏、PDF 重排缓存、长按选字抬手后显示工具栏、同章节连续跟手滑动；平板版保留完整手写笔批注与自由旋转。
- 阅读与批注：支持 PDF / Word / PowerPoint / EPUB / CAJ / TXT / Markdown / HTML；平板版提供钢笔、荧光笔、橡皮、压感与整笔/像素擦除、撤销、手写工具栏（全尺寸滑杆 + 细/中/粗预设）；两版均支持字符级选区、高亮、AI 追问、笔记与阅读日历。
- 书库与系统：书架封面按设备与方向自适应；居中双层悬浮导航与弹簧弹窗；主题、纸色、深色反色与字体设置；全量备份导出/恢复；文档快捷导出；GPU 双指缩放预览；API 密钥持久化。

## 安装

Android 8.0（API 26）及以上，使用系统 Android System WebView。手机版与平板版包名不同、独立沙箱，可同时安装。两版 2.2.2（build 18 / build 14）与各自历史包同包名同签名，可直接覆盖安装（含 2.2.1 → 2.2.2、2.2.0 → 2.2.2、2.1.9 → 2.2.2），书库、笔记、手写、封面缓存与已填的思维导图地址均保留；手机上此前最小化留下的悬浮球升级后不再出现。

## 文档

完整接手资料、问题与解决方案总表、构建手册见本地 `D:/AI/Fantas_design/Fantas ACA/`，不在公开仓库中分发。
