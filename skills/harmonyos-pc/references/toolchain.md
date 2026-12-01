# 工具链安装手册

环境实测：`HongMeng Kernel 1.13.0`、`aarch64`、musl、Toybox。包管理器是 **Harmonybrew**（Homebrew 的鸿蒙分支），只有一个 tap：`harmony/ohos`。

## Harmonybrew

```sh
~/.harmonybrew/bin/brew --version
~/.harmonybrew/bin/brew install <formula>
```

- 装出来的瓶子是 `arm64_ohos`（musl 原生），装完可直接跑，例如 `git 2.56.1`、`gh 2.106.0`、`node 26.13.1`、`openssl 4.1.0`。
- 没有 cask，`brew install --cask` 直接报不支持。
- 安装过程经常超过 30 秒，用后台方式跑并看日志：

```sh
setsid nohup ~/.harmonybrew/bin/brew install git > ~/tmp/brew-git.log 2>&1 &
```

### 装了也没用的东西

- `glibc` / `linux-headers`：能装成功，但**解决不了 glibc 程序无法运行**的问题。实测用它的 `ld-linux-aarch64.so.1` 去加载官方 Dart SDK，仍然 `failed to map segment from shared object`。省下这次下载。
- `brew search dart` / `flutter`：没有对应 formula（只匹配到一个无关的 `dar`）。

## git 与 GitHub

```sh
brew install git
git --version                      # git version 2.56.1
gh auth status                     # 应显示已登录的账号
gh auth setup-git                  # 让 git 走 gh 的凭据，https clone 才不要求输入密码
git clone https://github.com/<owner>/<repo>.git
```

没做 `gh auth setup-git` 时，`git clone` 私有仓库会报：

```
fatal: could not read Username for 'https://github.com': No such device or address
```

## Node

```sh
brew install node          # v26.13.1，musl 原生
export PATH="$HOME/.harmonybrew/opt/node/bin:$PATH"
node -v && npm -v
```

系统自带的 `/data/service/hnp/bin/node`（HNP 包管理器那份）**不能用**，一跑就 `Check failed: 12 == (*__errno_location()).` 然后 core dumped。一律用 brew 那份。

## Dart（没有 brew 包，走 oh-flutter 发布件）

鸿蒙官方工具链里的 Dart 是 `ohos_arm64` 的 musl 版本，由 oh-flutter 项目随 Flutter OH 一起发布。实测可用版本 **Dart 3.14.0**：

```sh
# 1. 下载（tag 可换成更新的 3.50.0+ohos-* 版本）
curl -sL -o ~/tmp/dartohos.zip \
  "https://gitcode.com/oh-flutter/flutter_flutter/releases/download/3.50.0+ohos-1.3.3/dart-sdk-linux-arm64.zip"

# 2. 解压到固定位置
mkdir -p ~/.local/opt && cd ~/tmp && unzip -q -o dartohos.zip -d ~/tmp/dsd
cp -r ~/tmp/dsd/dart-sdk ~/.local/opt/dart-sdk-ohos

# 3. 执行位（解压出来的文件默认 640，不加就 Permission denied）
chmod -R u+x ~/.local/opt/dart-sdk-ohos/bin

# 4. 验证，必须看到 ohos_arm64
~/.local/opt/dart-sdk-ohos/bin/dart --version
# Dart SDK version: 3.14.0 (stable) ... on "ohos_arm64"
```

发布件里不止一个 SDK 附件，别拿错：

| 附件 | 用途 |
| --- | --- |
| `dart-sdk-linux-arm64.zip` | **宿主可用**的 musl/aarch64 Dart（本文用这个） |
| `dart-sdk-ohos-linux-arm64.zip` | 只含 HAP 构建用的 `dartaotruntime` + `frontend_server`，不能当日常 dart 用 |

发布列表可直接查 JSON，不用翻网页：

```sh
curl -s "https://gitcode.com/api/v5/repos/oh-flutter/flutter_flutter/releases?per_page=100" \
  | grep -o '"tag_name":"[^"]*"'
```

### Dart 的启动方式（重要）

`dart pub global activate` 会生成一个 shim，但**那个 shim 跑不了**：

```
Error loading shared library .../bin/<pkg>.dart: Permission denied
.../<pkg>.dart is not an AOT snapshot, it cannot be run with 'dartaotruntime'
```

两种可靠做法，优先第一种（秒开）：

```sh
# A. 编译成原生可执行文件，只编译一次
~/.local/opt/dart-sdk-ohos/bin/dart compile exe bin/<entry>.dart -o ~/.local/bin/<name>
chmod 755 ~/.local/bin/<name>

# B. 包一层启动脚本（改代码不用重编，但每次启动慢）
cat > ~/usr/local/bin/<name> <<'EOF'
#!/bin/sh
exec "$HOME/.local/opt/dart-sdk-ohos/bin/dart" run "$HOME/Projects/<repo>/bin/<entry>.dart" "$@"
EOF
chmod 755 ~/usr/local/bin/<name>
```

两种方式生成的二进制都在家目录，避开 `/tmp` 不可执行的限制。

## 路径与权限

- 家目录 `$HOME`（realpath 形如 `/storage/Users/<当前用户>`）：可读可写可执行，工作区默认根是 `~/Projects`。
- `/tmp`：可写，但分区是 `nosuid` —— 脚本能跑，**ELF 一律 `Operation not permitted`**。
- `/data/local/tmp`、`/`、`/data` 的大部分：只读或拒绝访问，不要往那里放东西。
- 工具写出来的文件权限常是 `640`；需要执行就补 `chmod 755`。
