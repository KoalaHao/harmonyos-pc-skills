# 报错对照表

按报错关键词索引。每条都是在本机实际撞到过的，写的是真因和解法。

## `Permission denied`（执行某个文件时）

两种完全不同的原因，先看文件权限：

```sh
ls -la <file>          # 有没有 x 位？
```

| 现象 | 真因 | 解法 |
| --- | --- | --- |
| 模式是 `640` / `644`，没有 `x` | 下载、解压、工具写入的文件默认不带执行位 | `chmod 755 <file>` |
| 已经有 `x`，还是 `Permission denied` | 二进制在 `/tmp` 这类 `nosuid` 分区 | 挪到家目录再跑 |
| 已经有 `x`，家目录里也报错，且 `strings` 里有 `ld-linux` | 这是 glibc 程序 | 换 musl 版本，见 toolchain.md |

## `error while loading shared libraries: ...: failed to map segment from shared object`

官方 glibc 版 Dart SDK / 其他 glibc 二进制在 musl 上加载失败。

- 用 Homebrew 的 `glibc` + 它的 `ld-linux-aarch64.so.1 --library-path ...` 强上：**仍然失败**，同一句报错。不必再试。
- 正解：换 musl 原生版本（Dart 用 oh-flutter 的 `dart-sdk-linux-arm64.zip`）。

## `Operation not permitted`（执行 ELF 时）

`/tmp` 是独立分区且带 `nosuid`，在里面执行任何二进制都被拒，即使 `chmod 755` 也一样。
shell 脚本在 `/tmp` 反而能执行。

- 解法：可执行文件放 `~/.local/bin`、`~/usr/local/bin` 或项目目录。

## `Check failed: 12 == (*__errno_location()).` + `Signal 5 (core dumped)`

系统自带 `/data/service/hnp/bin/node` 在这台机器上崩溃。`node -e '1+1'` 也会挂。

- 解法：`brew install node`，用 `~/.harmonybrew/opt/node/bin/node`。
- 不要用 HNP 那份跑任何脚本，报错看起来像脚本 bug，其实是运行时挂了。

## `fatal: could not read Username for 'https://github.com': No such device or address`

git 没有可用凭据（非交互环境无法提示输入）。

- 解法：`gh auth setup-git`，再 clone。

## `fatal: not a git repository`（在明明有代码的目录里）

如果代码是 `curl` 下载的 tar.gz 解开的，目录里没有 `.git`。真正 clone 才有历史与 remote。

## `dartaotruntime` 报 `is not an AOT snapshot`

`dart pub global activate` 生成的 shim 调用了 AOT 运行时，但 Dart 源码不是 AOT 快照。

- 解法：`dart compile exe` 产出原生二进制，或写一层 `dart run` 的 sh 启动脚本。

## 命令没有输出、返回空、或整条命令超时

单条命令约 30 秒上限。安装、`pub get`、首次编译经常超时，超时会把输出一起丢掉，看起来像"什么都没发生"。

- 解法：`setsid nohup <cmd> > ~/tmp/job.log 2>&1 &`，然后另开一条命令读日志。

## 服务显示 `listening` 但 `curl` 返回 `http=000`

- 先确认进程真在：`cat ~/tmp/serve.log`、`pkill -f <signature>` 能否命中。
- `setsid nohup` 启动时若被同一条命令的 `sleep` 拖超时，进程可能随之被杀；分两条命令做。
- 用 `curl -s -m 6 -o /dev/null -w "http=%{http_code}\n"` 拿真实状态码，不要只看日志首行。
