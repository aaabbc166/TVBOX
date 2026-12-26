# TVBoxOSC
源码来自：https://github.com/q215613905/TVBoxOS

TVBoxOSC 是一个 Android 端影视聚合播放器（TV / 手机双端适配），应用本身不内置任何影视资源，而是通过用户提供的**配置地址**动态加载站点源、解析器、直播源与规则，提供统一界面、聚合搜索、点播播放、直播播放、网盘浏览与远程控制能力。

- 语言：Java 8 为主，少量 Kotlin（如 `WebController.kt`、`JavaUtil.kt`）
- 构建：`compileSdk 34` / `minSdk 21` / `targetSdk 28`，Gradle 7.5 + AGP 7.4.2
- 仓库：<https://github.com/aaabbc166/TVBOX>

## 下载

编译好的 Release APK 通过 GitHub Releases 发布（不再提交到仓库）：

<https://github.com/aaabbc166/TVBOX/releases/latest>

| APK | ABI | 品牌 | applicationId | 适用设备 |
| --- | --- | --- | --- | --- |
| `TVBox_release-arm64-generic.apk` | arm64-v8a | 通用 | `com.github.tvbox.osc.tk` | 64 位设备（推荐） |
| `TVBox_release-arm64-hisense.apk` | arm64-v8a | 海信 | `com.github.hisense.osc.tk` | 海信电视 64 位 |
| `TVBox_release-armeabi-generic.apk` | armeabi-v7a | 通用 | `com.github.tvbox.osc.tk` | 32 位设备 |
| `TVBox_release-armeabi-hisense.apk` | armeabi-v7a | 海信 | `com.github.hisense.osc.tk` | 海信电视 32 位 |

## 功能特性

| 模块 | 说明 |
| --- | --- |
| 首页推荐与分类 | 站点/分类切换、网格/列表展示、分页、筛选、文件夹模式、推荐位（豆瓣热播/站点推荐/观看历史） |
| 搜索 | 全局多源并发搜索、当前站点快速搜索、搜索历史与热搜词、遥控器屏幕键盘 |
| 影片详情 | 详情展示、剧集分组、收藏、窗口预览播放、快速搜索、推送、复制链接 |
| 点播播放 | 系统 / IJK / Exo(Media3) / 阿里云播放器，WebView/XWalk 嗅探解析，字幕（SRT/ASS/TTML/SCC/STL）、弹幕、M3U8 广告净化、DASH 代理、画中画、后台播放 |
| 直播 | TXT / M3U 直播源解析、频道分组与多线路切换、EPG 节目单与台标、直播设置、回看 |
| 网盘 | 本地存储、WebDAV、Alist 浏览与播放 |
| 历史 / 收藏 / 应用 | Room 本地数据、已安装应用列表与卸载 |
| 远程控制 | 本地 NanoHTTPD 服务（默认 9978）：网页遥控、搜索、推送、代理、文件管理、M3U8/DASH、DoH；AndServer（12345）Web 接口 |
| 配置与备份 | 配置地址管理、播放器/主题/语言/DNS 设置、数据库与偏好备份恢复 |

数据源支持四类站点：

| type | 类型 | 说明 |
| --- | --- | --- |
| 0 | XML 接口源 | 标准 `ac=videolist` / `ac=detail` 接口 |
| 1 | JSON 接口源 | 标准 JSON 接口 |
| 3 | Spider 源 | Java Jar 爬虫（`com.github.catvod.crawler.Spider`）或 JS 爬虫（QuickJS） |
| 4 | JSON 扩展接口 | FongMi 风格扩展参数（`filter` / `quick` / `play`） |

## 快速开始

### 环境要求

- JDK 11 或 17
- Android SDK Platform 34、Build-Tools 34
- Android Studio 可导入 AGP 7.4.2 项目的版本

### 构建命令

```bash
# 通用版 arm64（推荐）
./gradlew assembleArm64GenericRelease

# 其他变体
./gradlew assembleArmeabiGenericRelease
./gradlew assembleArm64HisenseRelease
./gradlew assembleArmeabiHisenseRelease

# Debug
./gradlew assembleArm64GenericDebug
```

Windows PowerShell 下使用 `.\gradlew ...`。

### 构建变体

维度为 `abi` × `brand`，组合后共 4 个变体：

| 维度 | 取值 |
| --- | --- |
| `abi` | `armeabi`（armeabi-v7a）、`arm64`（arm64-v8a） |
| `brand` | `generic`（通用版）、`hisense`（海信定制版，applicationId 不同） |

产物输出在 `app/build/outputs/apk/` 下，例如：

```text
app/build/outputs/apk/arm64Generic/release/TVBox_release-arm64-generic.apk
app/build/outputs/apk/arm64Generic/debug/TVBox_debug-arm64-generic.apk
```

### 安装与首次运行

```bash
adb install -r app/build/outputs/apk/arm64Generic/debug/TVBox_debug-arm64-generic.apk
```

首次启动时默认配置地址（`res/values/strings.xml` 中的 `app_source`）为空，会提示“源地址为空”。进入 **设置 → 配置源** 填写配置 JSON/XML 地址后即可加载站点、解析器与直播源。

## 默认参数

默认配置在 `app/src/main/java/com/github/tvbox/osc/base/App.java` 的 `initParams()` 中写入（仅当键不存在时生效），以代码值为准：

| 键 | 默认值 | 说明 |
| --- | --- | --- |
| `HOME_REC` | `1` | 首页推荐：0=豆瓣热播，1=站点推荐，2=观看历史 |
| `HOME_NUM` | `4` | 历史条数档位：0=20，1=40，2=60，3=80，4=100 |
| `PLAY_TYPE` | `1` | 播放器：0=系统，1=IJK，2=Exo，3=阿里，10=MX，11=Reex，12=Kodi |
| `IJK_CODEC` | `"硬解码"` | IJK 解码方案 |
| `PLAY_SCALE` | `0` | 画面缩放：0 默认、1 16:9、2 4:3、3 填充、4 原始、5 裁剪 |
| `BACKGROUND_PLAY_TYPE` | `0` | 后台播放：0 关闭、1 开启、2 画中画 |
| `SHOW_PREVIEW` | `true` | 详情页窗口预览播放 |
| `SEARCH_VIEW` | `1` | 搜索展示：0 文字列表，1 缩略图 |
| `PARSE_WEBVIEW` | `true` | 嗅探容器：true 系统 WebView，false XWalkView |
| `DOH_URL` | `0` | 安全 DNS：0 关闭、1 腾讯、2 阿里、3 360、4 Google、5 AdGuard、6 Quad9 |
| `HOME_LOCALE` | `0` | 语言：0 中文，1 英文 |
| `THEME_SELECT` | `0` | 主题：0 奈飞、1 哆啦、2 百事、3 鸣人、4 小黄、5 八神、6 樱花 |

> `DEBUG_OPEN` 每次启动都会被强制重置为 `false`，需要时在设置中手动开启。

## 项目结构

```text
TVBoxOSC/
├── app/                                # 主应用模块
│   ├── build.gradle                    # 构建配置、变体、签名、依赖
│   ├── libs/                           # 本地依赖（xwalk_shared_library、thunder.jar 等）
│   ├── schemas/                        # Room 导出的数据库 schema
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/js/lib/              # JS 爬虫公共库与默认资源
│       ├── java/
│       │   ├── com/github/tvbox/osc/   # 应用主包（ui/api/viewmodel/player/server/util...）
│       │   ├── com/github/catvod/      # 爬虫框架与网络/解析工具
│       │   ├── xyz/doikki/             # DKPlayer 播放器源码
│       │   ├── tv/danmaku/ijk/         # IJK Java 层
│       │   └── com/google/androidx/media3/ # Media3 定制补丁
│       ├── jniLibs/                    # IJK / P2P / 迅雷原生库
│       └── res/                        # 布局、资源、raw 网页控制台
├── quickjs/                            # QuickJS Android 模块（Java + JNI）
├── xwalk/                              # Crosswalk 运行时压缩包（不参与 Gradle 编译）
├── docs/wiki/                          # 项目 Code Wiki
├── build.gradle / settings.gradle / gradle.properties
├── BUILD_GUIDE.md
└── README.md
```

## 文档

- 完整代码 Wiki 见 [docs/wiki/README.md](./docs/wiki/README.md)，覆盖架构、启动配置、UI、数据层、数据源与爬虫、播放器、直播、远程控制、网盘、工具类、构建调试与关键类速查。

## 依赖与编译说明

- 本地依赖：`app/libs/xwalk_shared_library-23.53.589.4.aar`（XWalk 嗅探所需）、`thunder.jar`、`dec-0.1.2.jar`。`.gitignore` 中已用 `!app/libs/*.aar` 保留 `app/libs` 下的 aar，请勿删除该规则，否则克隆后会出现 `程序包 org.xwalk.core 不存在` 的编译错误。
- 原生库：`app/src/main/jniLibs/<abi>/` 下为 IJK（`libijk*.so`）、P2P（`libp2p.so`）、迅雷 SDK（`libxl_*.so`）；QuickJS 原生库在 `quickjs/src/main/jniLibs/<abi>/`。
- XWalk 运行时：仓库 `xwalk/` 目录自带 4 个 ABI 的 `crosswalk-apks-23.53.589.4-*.zip`，运行期由 `XWalkUtils` 下载或从该包解压加载。
- 签名：仓库不包含 keystore。`app/build.gradle` 会读取根目录 `keystore.properties`（`storeFile`、`storePassword`、`keyAlias`、`keyPassword`），缺省查找 `tvbox.keystore`；若密钥文件不存在则自动回退到 debug 签名，保证新克隆可直接构建。正式发布请配置自己的 keystore，CI 可通过仓库 Secret `KEYSTORE_BASE64` 注入。
- 更多构建与排错说明见 [BUILD_GUIDE.md](./BUILD_GUIDE.md) 与 [docs/wiki/12-构建运行与调试.md](./docs/wiki/12-构建运行与调试.md)。

## 注意事项

1. 应用不内置影视资源，所有数据源由用户自行配置，请仅用于技术学习与合法内容。
2. 远程控制服务默认监听局域网且无鉴权，包含文件上传/删除与代理接口，请仅在可信网络使用。
3. 配置地址变更后需在设置页返回以触发首页重新加载配置。

## 许可证

本项目基于 [Apache License 2.0](./LICENSE) 开源。
