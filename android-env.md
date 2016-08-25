# 安卓环境配置

## Windows

- 安装 [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- 添加指向您的 JDK 文件夹位置（例如 `C:\Program Files\Java\jdk1.8.0_77`）的系统变量 `JAVA_HOME`，并将 `bin` 添加到 `Path`
- 安装 [Android SDK （或 Android Studio）](https://developer.android.com/studio/index.html)
- SDK 默认安装路径为 `C:\Users\<your name>\AppData\Local\Android\sdk`。若您选择安装在该位置，无需进行以下步骤；否则需要配置环境变量如下：

```powershell
set ANDROID_HOME=<android sdk path>
set Path=%JAVA_HOME%\bin;%ANDROID_HOME%\tools;ANDROID_HOME\platform-tools;%Path%
```

##  MacOS & Linux

- 安装 [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- 安装 [[Android SDK （或 Android Studio）](https://developer.android.com/studio/index.html)](https://developer.android.com/studio/index.html)
- 安装 Xcode & CocosPod
- 执行 `pod setup`
