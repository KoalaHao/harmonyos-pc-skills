# 鸿蒙 PC：HAP 构建、安装与启动验收

本页命令在 **HarmonyOS 26.0.1 / API 26 / 2in1 / aarch64** 本机实测。最简单的 ArkTS 测试工程已生成签名 HAP，安装并启动成功；这不代表任意带原生库、前端工具链的工程也已构建通过。

## 先保护正在使用的应用

验证新工具链时新建独立工程或使用专门的测试 bundle，**不要拿正在使用的应用试覆盖安装**。先记下包名、版本与签名身份；不匹配的签名可能需要卸载，卸载会丢失应用数据与登录状态。

```sh
hdc list targets -v
hdc shell bm dump -n <bundle> | grep -E 'versionName|versionCode|fingerprint'
```

升级前先读项目的版本发布约定；不要从旧分支打一个低版本包覆盖现用版本。

## 本机 SDK 与构建环境

本机命令行工具位于：

```sh
ROOT=/data/service/hnp/hmos-clt.org/hmos-clt_1.0.0
export DEVECO_SDK_HOME="$ROOT/sdk"
export HOS_SDK_HOME="$DEVECO_SDK_HOME/default"
export OHOS_SDK_HOME="$HOS_SDK_HOME"
export NODE_HOME="$ROOT/node/bin"
export PATH="$HOME/.local/bin:$NODE_HOME:$PATH"
HVIGORW="$ROOT/hvigor/bin/hvigorw"
```

`local.properties` 可以为空；关键是上述 SDK 与 Node 环境。工程的 `targetSdkVersion` / `compatibleSdkVersion` 必须与 SDK 匹配，本机 `sdk/default/sdk-pkg.json` 是 API 26。

在项目根目录构建：

```sh
cd <project>
"$HVIGORW" --mode module -p module=entry@default -p product=default \
  assembleHap --no-daemon
```

首次完整构建可能超过 30 秒，按 `SKILL.md` 的后台任务方式保存日志，另开命令查看。必须看到真实 `BUILD SUCCESSFUL`，并检查产物：

```sh
entry/build/default/outputs/default/entry-default-signed.hap
```

带 `signingConfigs` 的调试工程会同时产出 `entry-default-signed.hap` 和 `entry-default-unsigned.hap`；**安装用 signed**。签名配置在 `build-profile.json5`，使用匹配 bundle、设备 UDID 的 `.cer` / `.p12` / `.p7b`；ELF 的 adhoc 自签和 HAP 的应用签名不是一回事。

本机独立测试工程 `~/Projects/HarmonyHello` 的实测日志：

```text
Finished :entry:default@SignHap
Finished :entry:assembleHap
BUILD SUCCESSFUL in 1 min 20 s 269 ms
```

本页示例沿用该测试工程的 `com.example.myapplication`；给其他工程用时，必须替换为自己的 bundle、ability 和路径。

## 通过 SSH 会话调用 hdc 安装并启动

本助手的 shell 工具实际通过 SSH 执行命令；回执中的 `remote=ssh` 也表明当前在 HiShell。已在该 SSH 会话里时，直接调用 `hdc`，不需要再 SSH 自连一次，也不需要让应用自己执行安装：

```sh
BUNDLE=<bundle>
ABILITY=EntryAbility
HAP=<project>/entry/build/default/outputs/default/entry-default-signed.hap

hdc install -r "$HAP"
hdc shell bm dump -n "$BUNDLE" | grep -E 'versionName|versionCode'
hdc shell aa start -b "$BUNDLE" -a "$ABILITY"
```

真实成功输出：

```text
msg:install bundle successfully.
AppMod finish
start ability successfully.
```

再通过设备进程或应用实际界面、功能验收：

```sh
hdc shell 'ps -ef | grep <bundle>'
```

`install -r` 只覆盖安装，**不会启动应用，也不证明功能正常**。应用数据通常保留，但进程可能停止；必须重新启动并验证，不能只看安装返回。升级前保留旧 HAP，便于回滚。

如果当前会话不能直接执行 `hdc`，可另开已授权的 SSH/HiShell 会话执行同样的命令，或让脚本 SSH 到本机再执行；这取决于当前控制通道权限。SSH 与 Wi-Fi 调试是两层连接：前者执行命令，后者让 `hdc` 连设备，都不绕过 HAP 签名要求。不要打印或提交 SSH 密钥、token、签名密码。使用 Wi-Fi 调试时先 `hdc tconn <ip:port>`，并要求 `hdc list targets -v` 为 `Connected`。

## 不能混淆的三件事

1. **宿主原生程序自签**：让本机 HiShell 能运行/加载 ELF，见 `pitfalls.md`。
2. **HAP 应用签名**：让鸿蒙接受安装包，需要正确的证书和 profile。
3. **应用沙箱拉起外部二进制**：还受应用权限、沙箱和二进制签名类型限制；纯 ArkUI HAP 成功安装不能证明这条链路可用。

## 尚未覆盖的验收边界

- 纯 ArkTS 测试工程构建、签名、安装、启动：本机已跑通。
- 任意第三方 npm 原生依赖、Git 交叉编译、完整 Cruxbot HAP 与更新：各自必须单独构建和验收，不能引用这里的成功结果。
