# 工具链安装手册

环境实测：`HongMeng Kernel 1.13.0`、`aarch64`、musl、Toybox。包管理器是 Harmonybrew，瓶装包为 `arm64_ohos`。

## Harmonybrew

```sh
~/.harmonybrew/bin/brew --version
~/.harmonybrew/bin/brew install <formula>
```

安装过程经常超过 30 秒，用后台方式跑并看日志：

```sh
setsid nohup ~/.harmonybrew/bin/brew install git > ~/tmp/brew-git.log 2>&1 &
```

`glibc` / `linux-headers` 即使能安装，也解决不了 glibc 程序无法运行的问题。`brew search dart` / `flutter` 没有对应 formula，不要再试其他 Dart 包名。

## git 与 GitHub

```sh
brew install git
gh auth login
gh auth setup-git
git clone https://github.com/<owner>/<repo>.git
```

本机已验证 `git 2.56.1`、`gh 2.106.0`。

## Node

```sh
brew install node
export PATH="$HOME/.harmonybrew/opt/node/bin:$PATH"
node -v && npm -v
```

本机实测 v26.13.1 / npm 11.20.0。不要用系统 HNP 的 `/data/service/hnp/bin/node`，它会崩溃。

Node 包的 `.node` 原生模块若报 `Permission denied`，在补执行位后仍失败，按 `pitfalls.md` 先移除 `.codesign` 再自签。本机 Rollup ARM64 模块已实测通过。

## Rust

```sh
brew install rust
export PATH="$HOME/.harmonybrew/bin:$PATH"
rustc --version
```

本机实测 `rustc 1.100.1`，自带 `aarch64-unknown-linux-ohos` target，无需先安装 rustup。Git 依赖使用 `CARGO_NET_GIT_FETCH_WITH_CLI=true`，编译时用包装后的 SDK clang 链接器给每个新生成的宿主 build script 自签，并设置 `OHOS_NDK_HOME` 到 SDK 的 `native` 目录，详见 `pitfalls.md`。

实测 `cargo build --locked --target aarch64-unknown-linux-ohos --release` 输出 `Finished release profile ... target(s) in 13m 34s`，生成 `libcrux_harmony.so`。这只证明 Rust 原生库编译成功，HAP 打包、签名与安装需另行验证。

### 纯命令行项目的最小可用链接器配方（已实测）

系统里没有任何 C 编译器，`cargo build` 第一关就报 `linker cc not found`。用 brew 的 musl gcc 可以在约 13 分钟里编完整个仓库（Cepheus 1.0.1 实测通过）：

```sh
brew install gcc binutils
mkdir -p ~/.local/bin
ln -sf ~/.harmonybrew/opt/gcc/bin/aarch64-linux-ohos-gcc ~/.local/bin/cc
ln -sf ~/.harmonybrew/opt/gcc/bin/aarch64-linux-ohos-g++ ~/.local/bin/c++

export PATH="$HOME/.local/bin:$HOME/.harmonybrew/opt/binutils/bin:$HOME/.harmonybrew/bin:$PATH"
export LD_LIBRARY_PATH="$HOME/.harmonybrew/opt/binutils/lib:$HOME/.harmonybrew/opt/gcc/lib:$HOME/.harmonybrew/opt/isl/lib:$HOME/.harmonybrew/opt/mpfr/lib:$HOME/.harmonybrew/opt/libmpc/lib"
export CARGO_TARGET_AARCH64_UNKNOWN_LINUX_OHOS_LINKER="$HOME/.local/bin/cc"
SDK=/data/service/hnp/hmos-clt.org/hmos-clt_1.0.0/sdk/default/openharmony/native
export RUSTFLAGS="-L native=$SDK/llvm/lib/aarch64-linux-ohos -L native=$SDK/sysroot/usr/lib/aarch64-linux-ohos"
cargo build --release
```

要点：

- `LD_LIBRARY_PATH` 不能省，否则 `as` 报 `libopcodes-*.so` 缺失、`cc` 报 `cannot execute 'as'`。
- `RUSTFLAGS` 的两个 `-L native` 是给 `-lunwind` / `-lc` 用的：brew gcc 的 `ld` 找不到 Rust 需要的 `libunwind`，只有 SDK 里那两份是 aarch64-ohos 版本。
- 产物 `target/release/<bin>` 权限是 `640`，必须 `chmod 755` 才能执行。
- 这条路线产出的 ELF 在本机可直接运行，不必再去 `.codesign` 重签。

## Dart

用 oh-flutter 发布件的 musl 版 Dart：

```sh
curl -sL -o ~/tmp/dartohos.zip \
  "https://gitcode.com/oh-flutter/flutter_flutter/releases/download/3.50.0+ohos-1.3.3/dart-sdk-linux-arm64.zip"
mkdir -p ~/.local/opt && cd ~/tmp && unzip -q -o dartohos.zip -d ~/tmp/dsd
cp -r ~/tmp/dsd/dart-sdk ~/.local/opt/dart-sdk-ohos
chmod -R u+x ~/.local/opt/dart-sdk-ohos/bin
~/.local/opt/dart-sdk-ohos/bin/dart --version
```

实测版本：`Dart SDK 3.14.0 ... on "ohos_arm64"`。

发布件里 `dart-sdk-linux-arm64.zip` 才是宿主日常 SDK；`dart-sdk-ohos-linux-arm64.zip` 只含 HAP 构建用的运行时，不能替代日常 SDK。

`dart pub global activate` 生成的 shim 跑不了。优先 `dart compile exe bin/<entry>.dart -o ~/.local/bin/<name>` 并按规则签名，或写一层 `dart run` 的 sh 启动脚本。

## 其他本机工具

- bash：`~/usr/local/bin/bash`（GNU bash 5.3）。
- Python：没有；用 node 或 Dart 写脚本。
- 编译鸿蒙三方库需要 `make` / `perl` 时，可用 `brew install make perl`。
- HarmonyOS SDK 的 `binary-sign-tool` 与 `hap-sign-tool` 是原生可执行文件，不是同名 `.jar`；位置见 `pitfalls.md`。

## 路径与权限

- 家目录 `$HOME` 可读写；工作区默认根是 `~/Projects`。
- `/tmp` 可写，但分区是 `nosuid`，ELF 不能执行，shell 脚本能跑。
- `/data/local/tmp`、`/`、`/data` 的大部分只读或拒绝访问，不要往那里放东西。
- 工具写出的文件可能没有执行位；补 `chmod` 后仍需检查 ELF 签名。
