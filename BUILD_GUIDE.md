# TVBoxOSC APK 构建指南

## 环境要求

### 1. 安装 Android Studio
- 下载地址：https://developer.android.com/studio
- 安装时选择 "Standard" 安装类型

### 2. 配置环境变量
在系统环境变量中添加：
```bash
ANDROID_HOME=C:\Users\<用户名>\AppData\Local\Android\Sdk
PATH=%PATH%;%ANDROID_HOME%\platform-tools;%ANDROID_HOME%\cmdline-tools\latest\bin
```

### 3. 安装必要的 SDK 组件
打开 Android Studio 的 SDK Manager，安装：
- Android SDK Platform 34
- Android SDK Build-Tools 34
- Android SDK Command Line Tools
- CMake
- NDK (如需编译原生代码)

## 构建步骤

### 方法一：使用 Android Studio（推荐）

1. **打开项目**
   - 启动 Android Studio
   - 选择 "Open an existing project"
   - 选择 `TVBoxOSC-main` 文件夹

2. **等待同步**
   - 首次打开会下载依赖，请耐心等待
   - 确保底部状态栏显示 "Sync finished"

3. **构建 APK**
   - 菜单栏选择 `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
   - 或点击工具栏的锤子图标

4. **获取 APK**
   - 构建完成后，右下角会显示提示
   - 点击 "locate" 定位到 APK 文件
   - 路径通常在：`app\build\outputs\apk\generic\arm64\release\`

### 方法二：使用命令行

1. **打开终端**
   - 在项目根目录打开 PowerShell 或 CMD

2. **执行构建命令**
   ```bash
   # 构建通用版本 (arm64)
   .\gradlew assembleGenericArm64Release
   
   # 构建 armeabi-v7a 版本
   .\gradlew assembleGenericArmeabiRelease
   
   # 构建所有版本
   .\gradlew assembleRelease
   ```

3. **获取 APK**
   - 构建完成后，APK 位于：
     - `app/build/outputs/apk/generic/arm64/release/TVBox_release-generic-arm64.apk`
     - `app/build/outputs/apk/generic/armeabi/release/TVBox_release-generic-armeabi.apk`

## 构建变体说明

项目配置了以下构建变体：

| 变体 | ABI | 说明 |
|------|-----|------|
| genericArm64 | arm64-v8a | 64位通用版本（推荐） |
| genericArmeabi | armeabi-v7a | 32位兼容版本 |
| hisenseArm64 | arm64-v8a | 海信电视定制版 |
| hisenseArmeabi | armeabi-v7a | 海信电视32位版 |

## 签名配置

项目已配置签名密钥，位于：`tvbox.keystore`

- 密钥别名：`tvbox`
- 密钥密码：`tvbox123`
- 有效期：10000天

**注意**：这是调试用的临时密钥，正式发布时请替换为自己的密钥。

## 常见问题

### 1. Gradle 同步失败
- 检查网络连接
- 尝试切换 Gradle 镜像源
- 在 `build.gradle` 中已配置阿里云镜像

### 2. 内存不足
- 在 `gradle.properties` 中增加内存配置：
  ```properties
  org.gradle.jvmargs=-Xmx4096m
  ```

### 3. 依赖下载慢
- 已配置阿里云 Maven 镜像
- 如需代理，在 `gradle.properties` 中添加：
  ```properties
  systemProp.http.proxyHost=127.0.0.1
  systemProp.http.proxyPort=7890
  ```

### 4. 构建失败
- 清理项目：`Build` → `Clean Project`
- 重新同步：`File` → `Sync Project with Gradle Files`
- 检查 Android SDK 版本是否匹配

## 输出文件

构建成功后，APK 文件命名格式：
```
TVBox_release-{brand}-{abi}.apk
```

例如：
- `TVBox_release-generic-arm64.apk` - 通用64位版本
- `TVBox_release-generic-armeabi.apk` - 通用32位版本

## 安装测试

构建完成后，可通过 ADB 安装到设备：
```bash
adb install -r app/build/outputs/apk/generic/arm64/release/TVBox_release-generic-arm64.apk
```

## 自定义构建

如需修改应用包名或签名，编辑 `app/build.gradle`：

```gradle
android {
    defaultConfig {
        applicationId 'your.package.name'  // 修改包名
    }
    
    signingConfigs {
        release {
            storeFile file('your-keystore.jks')  // 使用自己的密钥
            storePassword 'your-password'
            keyAlias 'your-alias'
            keyPassword 'your-password'
        }
    }
}
```

---

**提示**：首次构建可能需要 10-30 分钟下载依赖，请耐心等待。
