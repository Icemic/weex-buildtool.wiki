# Android 签名文件生成

## 使用keytool工具创建keystore

keytool是jdk自带的生成keystore的工具，可以$JAVA_HOME/bin下找到

```
keytool -genkey -storepass "pass123" -alias "mygame" -keypass "pass123" \
-keystore release.keystore -keyalg RSA -keysize 2048 -validity 10000
注意 双引号不可省略！如果省略引号，可能会有下面这个错误：
```

* storepass keystore的密码
* alias 别名
* keypass 签名的密码
* keystore 生成的keystore的名称
* keyalg  加密算法
* validity 有效期

根据提示输入相应信息即可创建release.keystore成功.
