# 颠球计数 APP - 完整开发说明

## 项目概述

这是一个基于AI视觉识别的Android足球颠球计数APP，使用后置摄像头实时追踪足球运动轨迹，自动统计颠球次数、高度、频率等数据。

## 项目目录结构

```
JuggleCounter/
├── app/
│   ├── src/main/
│   │   ├── java/com/juggle/counter/
│   │   │   ├── MainActivity.kt              # 入口Activity
│   │   │   ├── detector/
│   │   │   │   ├── BallDetector.kt          # 球检测算法（YUV颜色分析）
│   │   │   │   └── PoseDetector.kt          # ML Kit人体姿态检测
│   │   │   ├── counter/
│   │   │   │   ├── JuggleCounter.kt         # 颠球计数状态机算法
│   │   │   │   ├── TrajectoryFilter.kt      # 卡尔曼滤波轨迹平滑
│   │   │   │   └── HeightEstimator.kt       # 真实高度估算
│   │   │   ├── viewmodel/
│   │   │   │   └── JuggleViewModel.kt       # 核心状态管理
│   │   │   ├── data/
│   │   │   │   ├── model/SessionRecord.kt   # 训练记录数据模型
│   │   │   │   └── database/JuggleDatabase.kt # Room数据库
│   │   │   └── ui/screen/
│   │   │       ├── AppNavHost.kt            # 导航
│   │   │       ├── HomeScreen.kt            # 主页（最佳记录）
│   │   │       ├── CameraScreen.kt          # 摄像头+实时计数
│   │   │       ├── HistoryScreen.kt         # 历史记录列表
│   │   │       ├── SettingsScreen.kt        # 设置（身高/球颜色）
│   │   │       └── ResultsScreen.kt         # 训练结果页
│   │   └── res/
│   │       ├── drawable/ic_launcher_foreground.xml  # 卡通足球图标
│   │       └── values/ ...
│   └── build.gradle.kts
├── gradle/libs.versions.toml
├── build.gradle.kts
└── settings.gradle.kts
```

## 核心功能

### 1. 球追踪算法
- 使用YUV颜色空间分析每一帧图像
- 支持黑白足球、荧光黄、橙色、红色、蓝色等多种颜色
- 卡尔曼滤波消除检测抖动和误识别

### 2. 颠球计数
- 状态机算法：IDLE → RISING → FALLING → 计数
- 使用线性回归计算球的运动速度方向
- 过滤条件：振幅≥25像素 + 间隔≥180ms

### 3. 高度估算
- 自动标定：ML Kit检测头顶和脚踝位置
- 手动标定：基于设定的孩子身高比例
- 判断是否超过头顶高度

### 4. 数据记录
- Room SQLite数据库本地存储
- 统计排行：次数最多、时长最长、高度最高、超头顶最多、频率最快

## 构建APK步骤

### 环境要求
- Android Studio Hedgehog (2023.1.1) 或更新版本
- JDK 17
- Android SDK 34
- Gradle 8.2

### 方法一：Android Studio（推荐）
1. 打开 Android Studio
2. File → Open → 选择 JuggleCounter 文件夹
3. 等待 Gradle 同步完成
4. Build → Build Bundle(s) / APK(s) → Build APK(s)
5. APK 生成在 `app/build/outputs/apk/debug/app-debug.apk`

### 方法二：命令行构建
```bash
cd JuggleCounter

# Windows
gradlew.bat assembleDebug

# 或生成签名版release
gradlew.bat assembleRelease
```

### 方法三：在线构建（推荐用于首次使用）
1. 将整个 JuggleCounter 文件夹上传到 GitHub
2. 使用 GitHub Actions 或 Codemagic.io 在线构建
3. 下载生成的 APK

## 下载 Gradle Wrapper（必需）

项目缺少 `gradlew.bat` 和 `gradle/wrapper/gradle-wrapper.jar`，需要：
```bash
# 在有Android Studio的机器上，从任意Android项目复制wrapper文件
# 或者在Android Studio中打开项目，它会自动下载
```

## 安装使用说明

1. 允许未知来源安装（设置→安全→未知来源）
2. 安装 `app-debug.apk`
3. 授予摄像头权限
4. 进入设置，输入孩子身高
5. 点击开始训练
6. 将手机对准正在颠球的孩子
7. 确保孩子完整在画面中，光线充足

## 技术栈

| 组件 | 技术 |
|------|------|
| 界面 | Jetpack Compose + Material3 |
| 摄像头 | CameraX |
| 球检测 | YUV颜色分析（原生Kotlin） |
| 姿态检测 | Google ML Kit Pose Detection |
| 数据库 | Room SQLite |
| 状态管理 | ViewModel + StateFlow |
| 语言 | Kotlin |

## 调优建议

### 提高检测准确率
- **使用荧光黄足球**：检测准确率最高
- **光线充足**：避免逆光或过暗环境
- **合适距离**：孩子距摄像头2-4米
- **稳定手机**：将手机放在支架上

### 校准身高
- 孩子站在画面中央，点击 **校准** 按钮
- 确保全身出现在画面内

### 颜色调节
- 在设置中选择与你足球颜色匹配的选项
- 黑白足球需要充足光线
