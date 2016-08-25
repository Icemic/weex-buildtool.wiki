# Android 打包流程

## 基本环境
* JDK(必须)
* ANDROID SDK(必须，依赖JDK，编译打包时需要)
* Gradle (非必须,gradle wrapper会自动下载gradle)

## 母工程结构

```
Project
- inspector(调试模块)
- commons (调试模块依赖的模块)
- playground(主模块)
  -app(源代码)
  -signcheck-release(签名验证模块)
```

## 修改配置

* local.properties中设置Android sdk路径    

```
    sdk.dir=/Users/jinglong/Library/Android/sdk

```

* 修改应用标识（ApplicationId）  
app/build.gradle中  

```
android {

    defaultConfig {
        applicationId "com.alibaba.weex"（修改应用标识）
        minSdkVersion 15
        targetSdkVersion 23
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"

        ndk{
            abiFilters "armeabi-v7a"
            abiFilters "x86"
            abiFilters "armeabi"
        }
    }

}
```

* 修改应用名称

app/src/main/res/values/strings.xml中
```
<resources>
    <!-- 修改App名称只要替换下属XML标签包含内容即可（WEEX） -->
    <string name="app_name">WEEX</string>
</resources>
```


* 修改Weex入口、Debug服务器ip、版本号、版本名称、应用icon	
app/src/main/AndroidManifest.xml中
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.alibaba.weex"
    android:versionCode="1"(这里修改版本号)
    android:versionName="1.0.0"（这里修改版本名称）>
    
    <application
  android:name="com.jinglong.weexsample.WXApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        （icon有两种修改方法：
        	1.直接到app/src/main/res/mipmap-xxxdpi替换ic_launcher.png资源(推荐)
        	2.将图片拷贝到app/src/main/res/mipmap-xxxdpi，然后修改这里的引用 ）
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">

       （这里修改debug服务器ip）
        <!-- Debug server ip head -->
        <!-- Debug server ip tail -->
        <meta-data android:name="debug_host" android:value="ip"/>

        （这里修改Weex入口）
        <!-- Weex index(JS Bundle in asserts(like index.js) or url of JS Bundle on server(like http:***)) -->
        <!-- Weex index tail -->
        <meta-data android:name="weex_index" android:value="index.js" />

        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```
* 修改首页启动图（Splash）

```
修改替换app/src/main/res/mipmap-hdpi/weex_splash.png即可
```
* 修改签名文件

```
	signingConfigs {
        releaseConfig {
            keyAlias 'WeexSample'
            keyPassword 'jinglong'
            storeFile file('/Users/jinglong/WeexSample.keystore')
            storePassword 'jinglong'
        }
    }
```

* 打release包时加固APK

app/src/main/java/com/alibaba/weex/WXApplication.java文件
```
    （1. 先提供打包所用证书Sha1值再次Sha1的结果：比如be22de3e66094d851fbc2738c2e72804c6a8b3c6）
    /** weex tag head */
    private static final String TAG = "be22de3e66094d851fbc2738c2e72804c6a8b3c6";
    /** weex tag tail */
    private SpUtils mSpUtils;

    @Override
    public void onCreate() {
        super.onCreate();

        //don't delete it, it will be used in release version
        mSpUtils = new SpUtils(this);

        /** don't delete or edit it!!! */
        /** weex package prevent decompile head */
       （2. 如果是release版本就加上下面代码）  
        try {
            if (mSpUtils.isFirstInstall()) {
                try {
                    if (!SignCheck.checkSign(this, this.getPackageName(), TAG)) {
                        android.os.Process.killProcess(android.os.Process.myPid());
                        System.exit(-1);
                    }
                } catch (CertificateEncodingException e) {
                    e.printStackTrace();
                    android.os.Process.killProcess(android.os.Process.myPid());
                    System.exit(-1);
                }

                if ((getApplicationInfo().flags &=
                        ApplicationInfo.FLAG_DEBUGGABLE) != 0) {
                    android.os.Process.killProcess(android.os.Process.myPid());
                }

                mSpUtils.setInstalled();
            }
        }catch (Exception e){
            e.printStackTrace();
        }
        /** weex package prevent decompile tail */
    }
```

* 打release包时去除Debug内容

**1. 删除注释包围部分代码(具体示例如下)**  
   1.1 settings.gradle 中  
   1.2 app/build.gradle中  
   1.3 /playground/app/src/main/java/com/alibaba/weex/https/WXOkHttpDispatcher.java中  
   1.4 /playground/app/src/main/java/com/alibaba/weex/IndexActivity中  

```
/**
 * don' t delete or edit it, it will be used while packaging  release delete head  release delete tail
 * release delete head
 */
/** release delete head */
import com.google.zxing.client.android.CaptureActivity;
/** release delete tail */
```
**2. 删除代码模块**  
   2.1 删除playground/app/src/main/java_zxing文件夹及所有子文件  
   2.2 删除inspector文件夹及所有子文件  

## 打包
工程目录下执行gradle wrapper脚本即可

* macos
	* Debug: ./gradlew assembleDebug
	* Release: ./gradlew assembleRelease
* windows
	* Debug:gradlew assembleDebug
	* Release: gradlew assembleRelease

输出目录：

app/build/outputs/apk/app-debug.apk

app/build/outputs/apk/app-release.apk