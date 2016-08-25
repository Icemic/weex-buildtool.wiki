# Configure for Android

## Windows

- Install [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- Add environment variable `JAVA_HOME`, point to JDK (ex. `C:\Program Files\Java\jdk1.8.0_77`), and add `bin` folder to `Path`
- Install [Android SDK (or Android Studio)](https://developer.android.com/studio/index.html)
- Default path of SDK will be `C:\Users\<your name>\AppData\Local\Android\sdk`. You need do nothing if you choose default config, or you have to set the following environment variables:

```powershell
set ANDROID_HOME=<android sdk path>
set Path=%JAVA_HOME%\bin;%ANDROID_HOME%\tools;ANDROID_HOME\platform-tools;%Path%
```

##  MacOS & Linux

- Install [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- Install [[Android SDK (or Android Studio)](https://developer.android.com/studio/index.html)](https://developer.android.com/studio/index.html)
- Install Xcode & CocosPod
- Run `pod setup`
