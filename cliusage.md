# Pakeex工具使用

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

## Install node-gyp
if your
```
$ node-gyp --version
```
output less then `3.4.0` or no node-gpy installed in your system , please run below cmd to install or upgrade node-gyp
```
$ npm install -g node-gyp
```

## Before Start

在开始之前，需要先进行 Android 和 iOS 环境配置

- [安卓环境配置](android-env)
- [iOS环境配置](ios-env)

## Install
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


## 命令详解

```
$ pakeex build init [plaforms] [options]

- platforms
  - ios, 初始化 ios 打包工具
  - android, 初始化 android 打包工具
  - all, defalut，初始化两个平台的打包工具，为默认值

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
  - d, --debug，选择 debug 包，debug 包中包含有debug 工具

```

```
$ pakeex emulate [plaforms] [options]

调用设备打开位于 dist/ 目录中的应用

- platforms
  - ios,  ios app 预览
  - android,  android app 预览

- options
  - n， --name, 选择运行指定名字的程序
  --target release,  运行 release 包
```

```
$ pakeex run [plaforms] [options]

调用设备打开位于 dist/ 目录中的应用

- platforms
  - ios,  ios app 打包并且运行
  - android,  android app 预览

- options
  --target release,  运行 release 包
```
