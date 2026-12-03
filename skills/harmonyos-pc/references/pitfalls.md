# 报错对照表

按报错关键词索引。只收录本机实际撞到并复现过的原因与解法。

## `Operation not permitted`：ELF 有执行位，却不能运行或 `dlopen`

这不是只发生在 `/tmp`。本机用 SDK clang / Rust 新链接出的 ARM64 ELF，即使在家目录、权限为 `750`，仍会报：

```text
Operation not permitted (os error 1)
```

Rollup 的 `rollup-openharmony-arm64.node` 也出现过：

```text
Error loading shared library .../rollup.openharmony-arm64.node: Permission denied
```

### 根因

系统校验 ELF 的 `.codesign`。有执行位不等于允许加载；SDK clang 已经写入的签名块也不能直接重复签，会报：

```text
[SignElf] .codesign section already exists
```

### 已验证解法：摘旧签名，再自签

SDK 内两个工具位于：

```sh
SDK=/data/service/hnp/hmos-clt.org/hmos-clt_1.0.0/sdk/default/openharmony
OBJCOPY="$SDK/native/llvm/bin/llvm-objcopy"
SIGN="$SDK/toolchains/lib/binary-sign-tool"

"$OBJCOPY" --remove-section .codesign input.elf unsigned.elf
"$SIGN" sign -inFile unsigned.elf -outFile input.elf -selfSign 1
chmod 755 input.elf
rm unsigned.elf
```

本机实测：

- 新编译的最小 C 程序输出 `hello`，退出码 `0`；
- Rust `build_script_build` 可以启动，随后正常报缺少调用方传入的 `RUSTC`，不再被系统拦截；
- Rollup `.node` 自签后被 Node `require()` 成功加载。

可保存以下脚本，供链接器包装脚本和 npm 原生依赖使用：

```sh
#!/bin/sh
set -eu
SDK=/data/service/hnp/hmos-clt.org/hmos-clt_1.0.0/sdk/default/openharmony
for file do
  [ -f "$file" ] || continue
  tmp="${file}.resign.$$"
  "$SDK/native/llvm/bin/llvm-objcopy" --remove-section .codesign "$file" "$tmp"
  "$SDK/toolchains/lib/binary-sign-tool" sign \
    -inFile "$tmp" -outFile "$file" -selfSign 1 >/dev/null 2>&1
  rm -f "$tmp"
  chmod 755 "$file"
done
```

对每次链接生成的宿主可执行文件自动调用上述脚本；否则 Cargo 每生成一个新的 build script 就会再次卡住。`esbuild` 等部分 npm 包已经自带可接受的签名，只需补 `chmod +x`，不要用不能处理其文件格式的 `objcopy` 强行重签。

自签只解决本机 HiShell 中的原生加载校验；应用拉起外部原生程序还有沙箱与证书约束，不能由此推断 HAP 内也能运行。

## `Permission denied`（执行某个文件时）

两种不同原因，先看文件权限：

| 现象 | 真因 | 解法 |
| --- | --- | --- |
| 模式是 `640` / `644`，没有 `x` | 下载、解压、工具写入的文件默认不带执行位 | `chmod 755 <file>` |
| 已经有 `x`，还是 `Permission denied` | 检查分区限制及 ELF 代码签名 | 见上节；不要只反复 `chmod` |
| 已经有 `x`，且 `strings` 里有 `ld-linux` | 这是 glibc 程序 | 换 musl 版本，见 `toolchain.md` |

## `error while loading shared libraries: ...: failed to map segment from shared object`

官方 glibc 版 Dart SDK / 其他 glibc 二进制在 musl 上加载失败。

- 用 Homebrew 的 `glibc` + `ld-linux-aarch64.so.1 --library-path ...` 强上仍然失败。
- 正解：换 musl 原生版本（Dart 用 oh-flutter 的 `dart-sdk-linux-arm64.zip`）。

## `Operation not permitted`（执行 `/tmp` 中的 ELF）

`/tmp` 是独立分区且带 `nosuid`，在这里执行任何二进制都被拒，即使 `chmod 755` 也一样；shell 脚本能执行。可执行文件放家目录，同时按上节处理 `.codesign`。

## `Check failed: 12 == (*__errno_location()).` + `Signal 5 (core dumped)`

系统自带 `/data/service/hnp/bin/node` 在这台机器上崩溃。`node -e '1+1'` 也会挂。

- 解法：`brew install node`，用 `~/.harmonybrew/opt/node/bin/node`。

## `fatal: could not read Username for 'https://github.com': No such device or address`

git 没有可用凭据（非交互环境无法提示输入）。执行 `gh auth setup-git` 再 clone。

## `fatal: not a git repository`（在明明有代码的目录里）

如果代码是 `curl` 下载的 tar.gz 解开的，目录里没有 `.git`；真正 clone 才有历史与 remote。

## `dartaotruntime` 报 `is not an AOT snapshot`

`dart pub global activate` 生成的 shim 调用了 AOT 运行时，但 Dart 源码不是 AOT 快照。用 `dart compile exe` 产出原生二进制，或写一层 `dart run` 的 sh 启动脚本；新生成的原生 ELF 仍须正确签名。

## 命令没有输出、返回空、或整条命令超时

单条命令约 30 秒上限，超时会把输出一起丢掉。安装、`pub get`、首次编译用：

```sh
setsid nohup <cmd> > ~/tmp/job.log 2>&1 &
```

然后另开一条命令读日志。

## Cargo：`failed to start SSH session: Failed getting banner`

Cargo 内置 SSH 拉 Git 依赖失败，不一定是代码或 revision 问题。本机已验证可改用已配置的 Git HTTPS 凭据：

```sh
export CARGO_NET_GIT_FETCH_WITH_CLI=true
export PATH="$HOME/.harmonybrew/bin:$PATH"
gh auth setup-git
cargo fetch --locked --target aarch64-unknown-linux-ohos
```

## 服务显示 `listening` 但 `curl` 返回 `http=000`

先确认进程仍在、读服务日志；不要在启动服务的同一条命令里 `sleep` 等结果。用真实 HTTP 请求验收：

```sh
curl -s -m 6 -o /dev/null -w "http=%{http_code}\n" http://127.0.0.1:PORT/
```

## `hdc install -r` 成功后应用没打开 / 功能没验证

`install -r` 只负责覆盖安装，不负责启动，也不证明功能正确。用 `aa start -b <bundle> -a <ability>` 启动，再检查版本、进程与实际功能，见 `hap-build-install.md`。签名不匹配可能需要卸载，卸载会丢应用数据与登录状态；不要拿正在使用的应用试错。
