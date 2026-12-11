# 源码与构建

应用仓库只维护 Android UI、管理后端和封装逻辑。EFI、模块、原生修补工具分别在 Canoe 和 Hawi 源码仓库。

## 云端构建

`sources.lock.json` 固定两个平台仓库及完整提交号。GitHub Actions 先分别构建两份组件，再核对来源和逐文件摘要，封装到 APK。构建记录保存应用提交及平台提交。

修改平台源码后先提交平台仓库，再更新应用的锁定提交。不要只把本地编译好的二进制塞进应用替代来源记录。

## 本地构建

需要 Linux、JDK 21、Android SDK 37，以及平台构建需要的 NDK 和原生工具链。

在两个平台仓库分别执行 `make target_android_app_payload`，取得 `tools/app_payload/build/canoe-payload.zip` 和 `hawi-payload.zip`。然后在应用仓库执行：

```sh
make assets   CANOE_PAYLOAD=/path/to/canoe-payload.zip   HAWI_PAYLOAD=/path/to/hawi-payload.zip   CANOE_REVISION=<40位提交号>   HAWI_REVISION=<40位提交号>
./gradlew assembleDebug
```

Release 构建使用固定签名，需配置 `SIGNING_STORE_FILE`、`SIGNING_STORE_PASSWORD`、`SIGNING_KEY_ALIAS`、`SIGNING_KEY_PASSWORD`。私钥不随源码分发；自行构建可以调试版本开发，不能用另一份签名覆盖已安装正式版。

正式版由维护者配置仓库 Secrets，云端检查签名身份后构建。分发包含 APK、SHA256SUMS、sources.lock.json 和 build-provenance.json。

应用基于 SuperTurtleDev/gbl_root_canoe 中的管理器适配，使用 GPL-3.0。组件许可及来源见应用内置许可文件和源码仓库 NOTICE。
