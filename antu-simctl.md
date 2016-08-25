# iOS 模拟器/真机模块

## 背景&功能
在打包完成后，在电脑上启动模拟器并且安装、打开应用。功能：
- 命令行操作
- 需要`xcode`环境
- 选择不同设备类型，并启动模拟器
- 安装打包完的`.app`应用文件，并开启应用

## 技术方案
依赖`xcode`提供的`xcrun`和`xcrun simctl`相关接口api实现管理。

依赖`node.js`的`commander`和`inquirer`等库实现命令行控制和交互功能。

依赖`node`平台使用`javascript`语言处理模块逻辑。

## 必要参数
- 目标应用应用app所在路径，如`./dist/HelloWorld.app`
- 应用的bundle id，如`com.taobao.HelloWorld`
- 目标包为release还是debug
- 目标包是要运行在模拟器上还是真机上，两者使用不同SDK
- 如果是要打真机运行包，则需要传入证书`code sign identity`及`provision profile`

## 具体步骤

1. 判断是否有模拟器正在运行，有则跳到第四步，否则执行第二步
2. 用户选择启动的设备
3. 启动设备
4. 安装应用程序app文件
5. 在设备上打开应用

以上步骤都在命令行情况下完成，包括用户选择设备。

## 流程图
![Horizontal_Cross_Functional_Template__1_](http://aligitlab.oss-cn-hangzhou-zmf.aliyuncs.com/uploads/seal/pakeex/25c1ce8b83c76a0430d7fba81145a95d/Horizontal_Cross_Functional_Template__1_.png)