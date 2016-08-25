# weex buildtool 命令行使用手册
 
## Pre Install
some dependencies need recent version of npm to install

if your
```
$ npm --version
```
output less then `2.15.1`, please run below cmd to upgrade your npm at first
```
$ npm install -g npm
```

### Install node-gyp
if your
```
$ node-gyp --version
```
output less then `3.4.0` or no node-gpy installed in your system , please run below cmd to install or upgrade node-gyp
```
$ npm install -g node-gyp
```



##  打包 ios 应用之前

运行 iOS 打包需要以下环境：
- 安装 `Xcode`
- 安装 [Cocoapods](https://guides.cocoapods.org/)

### Xcode 安装

直接通过 `App Store` 进行安装。

### Cocoapods 安装 & 配置

Weex 的 CocoaPods 构建在 `Ruby` 环境，要求 `Ruby` 版本大于 `2.2` 。
```
$ Ruby --version 
```
版本小于 `2.2`，要首先安装 `Ruby`: 

### Ruby 安装

如果 `Ruby` 版本小于 `2.3` 可以通过 [ rvm ](http://www.rvm.io/) 和 [ brew ](http://brew.sh/) 等工具进行安装，推荐使用 `rvm` 安装。

`rvm` 提供 `Ruby` 环境切换功能，如果使用 `Homebrew` 安装，要手动加入环境变量，否则不能改变`Ruby`版本。

[安装 Ruby](https://www.ruby-lang.org/zh_cn/documentation/installation/)

#### 使用 `rvm` 安装 `Ruby`

[rvm](https://rvm.io/) 是一个命令行工具，可以提供一个多版本 Ruby 环境的管理和切换

- rvm 安装

```shell
$ curl -L get.rvm.io | bash -s stable
$ source ~/.bashrc
$ source ~/.bash_profile
```

- 修改 rvm 的 Ruby 安装源到国内的[淘宝镜像服务器](https://Ruby.taobao.org/)，这样能提高安装速度。

```shell
$ sed -i -e 's/ftp\.Ruby-lang\.org\/pub\/Ruby/Ruby\.taobao\.org\/mirrors\/Ruby/g' ~/.rvm/config/db
```
- Ruby 的安装与切换

```shell
# 安装一个 Ruby 版本
$ rvm install 2.3.0

# 使用一个 Ruby 版本
$ rvm use 2.3.0

# 查询已安装的 Ruby
$ rvm list

```

#### 使用 `brew` 安装 `Ruby` ：

- 命令行安装 Ruby

```shell
$ brew update
$ brew install Ruby
```

这将安装最新版的 Ruby， 如果

```
$ Ruby --version 
```

没有变化，则需要设置环境变量: 

- 设置环境变量

不需要删除原本Ruby的环境变量 `/usr/bin/Ruby` ，只需要更改 PATH 环境变量，将  `/usr/local/bin` 添加到 PATH 的前面，这样系统就会首先用找到 `/usr/local/bin` 路径下我们用 `brew` 安装的 `Ruby`。

打开自己目录下的  `.profile`  或者  `.bashrc`  或者 `.bash_profile`  或者 `.zshrc` 文件，取决于你的命令行环境。如我的位置：` /Users/huguang/.profile `，用vim打开。

在文件末尾加入：
```
# for brew install

export PATH=/usr/local/bin:$PATH

```
然后重启终端，或者
```
$ source  /Users/huguang/.profile
```

就可以使用新版本 Ruby。

检验一下：

```shell
$ Ruby --version
Ruby 2.3.0p0 (2015-12-25 revision 53290) [x86_64-darwin15]

$ which Ruby
/usr/local/bin/Ruby                 注意：系统的是 /usr/bin/Ruby
```

####  安装  `Cocoapods `

安装好 `Ruby` 环境后，通过命令行安装 `CocoaPods` ：

```
$ sudo gem install cocoapods
```
如果网络情况不好，可以使用 `gem` 的 [taobao 镜像](https://Ruby.taobao.org/)。

```shell
$ gem sources --add https://Ruby.taobao.org/ --remove https://Rubygems.org/
$ gem sources -l
*** CURRENT SOURCES ***

https://Ruby.taobao.org
# 请确保只有 Ruby.taobao.org
$ gem install rails
```

安装好 `cocoapods` 后，需要在 bash 运行 `$ pod setup` ，如果接下来正常运行，则忽略以下步骤，至此您的 ios build 环境已经配置完毕。

在执行这个命令时，有可能卡在下载 repo 的阶段（要下载一个将近300M的仓库文件）。

```shell
$ pod setup
Setting up CocoaPods master repo
```

通过手动方式解决这个问题，直接在 `~/.cocoapods/repos` 目录下运行 `$ git clone https://github.com/CocoaPods/Specs.git`。

如果还是无法下载，直接从 [CocoaPods 仓库](https://github.com/CocoaPods/Specs)下载 `zip` 包，解压文件夹到`~/.cocoapods/repos`目录下，把文件夹名改为`master`，在`master`目录中执行：
```
$ git init
$ git remote add origin https://github.com/CocoaPods/Specs.git
```
这一步是关联远程仓库，如果不做，pod会提示无法检测更新。

关联到远程仓库之后，就可以在iOS工程下运行 `pod install` 等相关命令安装依赖。

至此，ios 打包的环境已经配置完成。


##  打包安卓应用之前

### Windows

- 安装 [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- 添加指向您的 JDK 文件夹位置（例如 `C:\Program Files\Java\jdk1.8.0_77`）的系统变量 `JAVA_HOME`，并将 `bin` 添加到 `Path`
- 安装 [Android SDK （或 Android Studio）](https://developer.android.com/studio/index.html)
- SDK 默认安装路径为 `C:\Users\<your name>\AppData\Local\Android\sdk`。若您选择安装在该位置，无需进行以下步骤；否则需要配置环境变量如下：

```powershell
set ANDROID_HOME=<android sdk path>
set Path=%JAVA_HOME%\bin;%ANDROID_HOME%\tools;ANDROID_HOME\platform-tools;%Path%
```

###  MacOS & Linux

- 安装 [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), 安装 JDK的方法参考: [**如何为 Mac 安装 Java？**](https://www.java.com/zh_CN/download/help/mac_install.xml)
- 安装 [[Android SDK （或 Android Studio）](https://developer.android.com/studio/index.html)](https://developer.android.com/studio/index.html)


至此，您的安卓打包环境已经配置完成。



### Install

```
$ tnpm install -g @ali/pakeex-cli
```

## 快速上手

初始化 weex 工程，并且下载依赖
```
$ pakeex init && tnpm install
```

初始化打包工具
```
$ pakeex build init

```

打包 ios 工程，并且在设备(模拟器，真机)中运行
```
$ pakeex run ios

```



## 使用说明

#### 初始化

初始化打包工具时，可以指定 ios 工程或者 android 工程的路径:

```
$ pakeex build init ios -u https://github.com/VeHan/Weex-Pakeex-iOS-Template/archive/master.zip
```

iOS 工程需要遵循的规范:[http://gitlab.alibaba-inc.com/seal/pakeex/wikis/iOSTemplateExtendProject](http://gitlab.alibaba-inc.com/seal/pakeex/wikis/iOSTemplateExtendProject)

安卓工程需要遵循的规范: [http://gitlab.alibaba-inc.com/seal/pakeex/wikis/AndroidTemplateExtendProject](http://gitlab.alibaba-inc.com/seal/pakeex/wikis/AndroidTemplateExtendProject)

*注意*: 使用 -u 参数指定工程路径时，需要在命令后面加上平台 **android** 或者 **ios** 

#### 运行

初始化完成之后，可以直接在真机或者模拟器上运行您编写的 weex 工程。

```
$ pakeex run ios 
$ pakeex run android
```

因为 iOS 平台下，真机与模拟器安装的程序有所区别，所以在打包之前首先需要您选择真机还是模拟器。

```
? Where would you like to install the app (Use arrow keys)
❯ Simulator
  Real Device
```

接下来您只要等待一小段时间，等到打包程序运行完毕，会自动唤起模拟器安装并且运行程序。

如果希望在真机上安装程序，首先您需要拥有一个开发者证书，否则您只能通过 Xcode7 以上的版本打开工程，使用 Xcode 进行打包安装。

确认您已经安装好开发者证书。

在工程的 config 目录里面有一个 `config.ios.js`，打开该文件，在certificate 中填写您的证书信息，**codeSignIdentity** 填写您的证书名称，**provisionProfile** 填写您的签名描述文件。

#### debug

在工程中我们为 debug 模式预至了一些功能，方便您在开发过程中进行调试。

您可以直接更改您的 weex 工程(.we 文件)，应用信息会及时刷新您的改动，如果改动没有生效，您可以点击刷新按钮进行刷新。

run 命令默认是 debug 模式，不需要您增加其他参数。如果你希望命令行意义更加明确，可以使用

```
$ pakeex run ios -d
$ pakeex run android -d
```

这与

```
$ pakeex run ios 
$ pakeex run android 
```

是一致的。

这个过程中生成的包在 dist 目录中，并且在下一次打包时会删除，所以如果您需要保存打包的结果，务必记得拷贝里面的文件。

#### release

release 包中没有这些功能，这是由您的 weex 工程制成的一个完整的安装包。您可以将其直接发布到应用商店。

使用 build 命令可以直接生成 release 包

```
$ pakeex build ios 
$ pakeex build android 
```

同样地，我们也提供了  -d 参数，使得 pakeex 可以打 debug 包。

```
$ pakeex build ios  -d
$ pakeex build android -d
```



有时，可能希望在真机上，或者模拟器上预览 debug 包的效果，因此，我们在 run 命令中提供了 release 参数。

使用 release 参数，run 命令将生成 release 包。

```
$ pakeex run ios -r
$ pakeex run android  -r
```



#### 预览

打包比较耗时，您可以使用 emulate 命令直接打开已经生成的包。

```
$ pakeex emulate ios  
$ pakeex emulate android 
```

我们默认在 dist 目录中已经有可以运行的程序了，如果使用这条命令遇到了问题，您可以使用 run 命令重新打包。

#### 证书与签名

- 安卓

  您需要在 config.android.js 配置文件中提供 keystore，password，aliasname，storePassword。更详细的信息可以参考配置文件相关文档

- iOS

  您需要在 config.ios.js 配置文件中提供codeSignIdentity，provisionProfile，iOS 的证书必须首先安装。更详细的信息参考配置文件相关文档



#### html

```
$ pakeex build html
$ pakeex emulate html
$ pakeex run html
```

这三条命令都可以将 weex 工程编译成 js Bundle，并且使用浏览器进行预览。



## 命令详解

```
$ pakeex build init [plaforms] [options]

- platforms
  - ios, 初始化 ios 打包工具
  - android, 初始化 android 打包工具
  - all, defalut，初始化两个平台的打包工具

- options
  - u, --url, 打包工程地址，默认为我们提供的工程
```

```
$ pakeex build [plaforms] [options]

- platforms
  - ios,  ios 工程打包
  - android,  android 工程打包
  - html, defalut，初始化两个平台的打包工具，为默认值

- options
  - d, -- debug，选择 debug 包，debug 包中包含有debug 工具
  - r, -- release，选择 release 包，release 包是可以发布的应用
```

```
$ pakeex emulate [plaforms] [options]

调用设备打开位于 dist/ 目录中的应用

- platforms
  - ios,  ios app 预览
  - android,  android app 预览
```

```
$ pakeex run [plaforms] [options]

调用设备打开位于 dist/ 目录中的应用

- platforms
  - ios,  ios app 打包并且运行
  - android,  android app 预览

- options
  - d, -- debug，选择 debug 包，debug 包中包含有debug 工具
  - r, -- release，选择 release 包，release 包是可以发布的应用
```
