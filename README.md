# TVBox Lite

一个从零写的 TVBox 风格 Android 播放器：订阅 JSON、多站点、本地/远程 Python 源、Media3 播放、直播、弹幕，以及**图集 `pics://` 书页翻篇**。

> 说明：本工程在无法编译的环境里编写，**首次 CI 可能需要修 1–2 处编译错误**。代码结构已尽量保守（不用 Compose、不用 ViewBinding、不依赖 JitPack）。

---

## 功能

- **订阅 JSON（TVBox 格式）**：`sites` 多站点、`lives` 直播源；支持 URL 导入、本地 JSON 导入。
- **本地 `.py` 导入**：从文件管理器选 `.py`，复制到应用私有目录，作为 TVBox Python 源（Chaquopy 3.11）加载。
- **HTTP JSON 源**：`type=1` 的标准 `ac=list / ac=detail / wd=` 接口。
- **视频播放**：Media3 ExoPlayer，mp4 直链 + HLS(m3u8)，支持透传 headers。
- **全屏播放器界面**（对齐 NewBox/FongMi 风格）：
  - 顶部：返回、标题、实时分辨率、投屏、亮度、收藏、信息、播放参数、电量/时间；
  - 中间：播放/暂停；右侧：锁定、旋转；
  - 底部：进度条（星形滑块）+ 17 个功能键：换源 / 全屏 / EXO / 硬解 / 播放参数 / 硬解能力 / 倍速 / 原始 / LUT / 刷新 / 循环 / 字幕 / 音轨 / 视轨 / 片头 / 片尾 / 弹幕；
  - “播放参数”整屏诊断：视频/音频格式、实时网速与码率估算、内存、起播耗时、设备/系统/芯片/屏幕/WebView/网络环境。
- **直播**：解析 `lives` 分组，网格选台，直接起播。
- **弹幕**：设置里填弹幕接口模板（`{title}` 占位），播放页叠加滚动弹幕（XML / JSON 均可）。
- **图集 `pics://`**：详情页点“图集”不再走播放器，而是打开 **GalleryActivity**：ViewPager2 3D 书页翻页、双指缩放、双击放大、左右滑动、保存原图。
- **深色 UI**，手机/平板/电视盒子通用。

## 目录

```
app/src/main/java/com/tvboxlite/app/
├── App.kt
├── data/        Models.kt / ConfigRepository.kt
├── net/         Http.kt
├── spider/      Spider.kt / ApiSpider.kt / PySpider.kt
├── danmaku/     DanmakuParser.kt / DanmakuView.kt
└── ui/          MainActivity / HomeFragment / DetailActivity / PlayerActivity
                 GalleryActivity / GalleryAdapter / LiveFragment / SettingsFragment
                 Adapters / ZoomImageView
app/src/main/python/
├── pybridge.py           Kotlin ↔ Python 桥
└── base/spider.py        TVBox Python 源基类兼容层
```

## 构建（推荐：GitHub Actions）

1. 新建一个 GitHub 仓库，把本目录全部推上去（`main` 分支）。
2. 打开 **Actions → Build APK → Run workflow**（push 也会自动触发）。
3. 构建完成后在 **Artifacts** 下载 `TVBoxLite-debug`，解压得到 `app-debug.apk`。
4. 传到手机/盒子上安装即可（debug 签名，可直接装）。

工作流在 `.github/workflows/build.yml`，使用 JDK 17 + Python 3.11 + Gradle 8.6。

## 本地构建

- Android Studio Hedgehog / Iguana 及以上，JDK 17。
- 本机需要 Python 3.11（Chaquopy 的 `buildPython("python3.11")`），加入 PATH。
- 直接 Run `app`，或命令行 `gradle :app:assembleDebug`。

没有电脑也可以在手机上用 **AndroidIDE**（支持 AGP 8.x + JDK 17）打开本工程构建。

如果 Chaquopy 版本和你的 AGP 不兼容，改 `build.gradle.kts` 里的 `com.chaquo.python` 版本即可（当前 16.0.0）。

## 使用

### 1. 添加订阅

设置页：

- 输入 `https://.../config.json`（TVBox 标准配置）→「添加订阅」；
- 或「导入 JSON」选本地配置文件；
- 导入后在「首页」下拉选择站点。

最小配置示例见 `sample/config.sample.json`。

### 2. 导入本地 Python 源

设置页 →「导入 .py」→ 选 `One_修复.py`。

- 文件被复制到 `/data/data/com.tvboxlite.app/files/spiders/`；
- 以 `type=3`、`api=<绝对路径>` 的形式加入站点列表；
- 回首页，下拉里会出现 `One_修复`，选中即可。

> 想先验证图集翻页：把 `sample/demo_gallery_spider.py` 导入即可，里面有一个 10 页的 `pics://` 图集和一个测试视频。

> Python 源里如果 `from base.spider import Spider`，工程已带兼容层，不会 ImportError。
> 源依赖第三方包（requests 等）时，需要在 `app/build.gradle.kts` 的 `chaquopy { defaultConfig { pip { install("requests") } } }` 里补上。

### 3. 图集翻页

`One_修复.py` 的详情页会生成：

```
图集1 → 图片$pics://https://img1&&https://img2&&...
```

点这个条目时，`DetailActivity` 检测到 `pics://` 后直接打开 `GalleryActivity`：

- 左右滑动 = 翻页（3D 旋转 + 书脊阴影）；
- 双指缩放 / 双击放大 / 拖动；
- 底部显示页码，右上角保存原图到相册。

### 4. 弹幕

设置页填弹幕接口，例如：

```
https://danmu.example.com/api?title={title}
```

返回 `<d p="时间,模式,字号,颜色,...">文本</d>` 的 XML（弹弹play/TVBox 常用格式）或 `[{"time":1.2,"text":"...","color":16777215}]` 的 JSON 均可。播放页右上角「弹幕」开关。

## 已知限制

- 只支持 `type 0/1`（HTTP JSON）与 `type 3`（Python）；`type 2` JS 源、`jar` 源未实现。
- `type 0` 的 XML 接口按 JSON 解析，可能失败（建议用 type 1）。
- 不含 EPG、投屏、倍速以外的播放器设置、豆瓣推荐。
- 弹幕接口需自己提供，默认关闭（模板为空）。
- 图集数量很多时一次性传 ArrayList，极端大图集会受 Binder 1MB 限制（当前 `One_修复.py` 每组 20 张，安全）。

## 免责声明

本项目仅用于学习 Android 开发与播放器技术，不提供、不存储、不分发任何影视内容。订阅源与播放地址由用户自行添加，请遵守当地法律法规与版权规定。
