---
name: harmonyos-pc
description: 在鸿蒙电脑（HarmonyOS PC / 2in1，HongMeng Kernel + musl + Toybox 用户态）上干活时使用。用来判清哪些命令能跑、装工具链（git、gh、node、Dart）、绕开 glibc 可执行文件、文件权限与 /tmp 不能执行程序、后台长任务与端口验收这些坑。触发场景：在鸿蒙 PC 上 clone / 构建 / 起本地服务 / 排查 "Permission denied"、"failed to map segment"、"Operation not permitted"、"core dumped"。
---

# 在鸿蒙电脑上工作

这台机器不是 Linux 发行版。内核是 `HongMeng Kernel 1.13.0`（`aarch64`），C 库是 **musl**，用户态是 Toybox 精简工具集。
把熟悉的 Linux 经验直接搬过来会连续踩坑。先按本文判断可行性，再动手。

## 三条铁律

1. **只用 musl 原生程序。** 官方 glibc 版二进制（Dart、Node 官方包、多数 .deb/AppImage）在这里跑不起来，换 loader 也救不回来。要么用 Harmonybrew 的 `arm64_ohos` 瓶装包，要么找项目自己发的 musl/ohos 版本。
2. **执行位和 ELF 签名都要检查。** 下载、解压、复制出来的可执行文件先 `chmod 755`；新编译的 ELF 或 npm `.node` 模块即使已有 `x`，也可能因 `.codesign` 报 `Operation not permitted` / `Permission denied`。先移除旧 `.codesign` 再 `binary-sign-tool -selfSign 1`，实测步骤见 `references/pitfalls.md`。
3. **`/tmp` 不能执行 ELF。** 那个分区是 `nosuid`，二进制一律 `Operation not permitted`（shell 脚本反而能跑）。可执行文件放在家目录下。

细节见 [references/toolchain.md](references/toolchain.md)（装什么、怎么装）、[references/pitfalls.md](references/pitfalls.md)（报错对照表）和 [references/hap-build-install.md](references/hap-build-install.md)（HAP 构建、签名、安装、启动验收）。

## 开工前先探一次环境

不要假设。先用一条命令确认当前能力，再决定方案：

```sh
uname -sr; uname -m
command -v git gh curl unzip node dart bash
ls -la ~/.harmonybrew/bin | head
```

判断口径：

- `~/.harmonybrew/bin/*` 里存在且能跑（`<cmd> --version` 有输出）→ musl 原生，可放心用。
- `strings -a <bin> | grep -m1 ld-musl` 有结果 → musl 动态程序；出现 `ld-linux` / `GLIBC_2.` → glibc 程序，在这台机器上必然失败，直接换方案。
- `unzip`、`curl`、`tar`、`node` 等还在用 Toybox 自带版本时，行为与 GNU 版有差异（`tar` 是 `toybox` 别名）。

## 工具链现状（已验证）

| 需要 | 状态 | 做法 |
| --- | --- | --- |
| git | 需安装 | `brew install git`（musl 版，含依赖 curl/openssl） |
| gh | 已装 | `~/.harmonybrew/bin/gh`，事先用 `gh auth login` 登录；`gh auth setup-git` 后可直接 https clone |
| node / npm | 需安装 | `brew install node`（`arm64_ohos` 瓶装，v26 实测可用） |
| Rust | brew 可装 | `brew install rust`，v1.100.1 自带 ohos target；编译时给新链接的宿主程序自签 |
| Dart | brew 里没有 | 用 oh-flutter 的 musl 版 Dart，见 `references/toolchain.md` |
| python | 没有 | 用 node 或 Dart 写脚本，别指望 `python3` |
| make / perl | brew 可装 | `brew install make perl` |
| bash | 有 | `~/usr/local/bin/bash`（GNU bash 5.3），Toybox `sh` 之外想用更好语法时用它 |

`brew search dart` 只返回一个无关的 `dar`，别再试其他 Dart 包名。

### 新编译的 ELF 不能只看执行位

SDK clang 与 Rust 新链接出的宿主程序，可能已有 `x` 却报 `Operation not permitted`；SDK clang 已写的签名块也不可直接重复签。本机实测：用 `llvm-objcopy --remove-section .codesign` 去掉旧段，再用 `binary-sign-tool sign -selfSign 1` 自签，最小 C 程序输出 `hello`，Rust build script 也能启动。

Cargo 需把链接器包装为“先链接，再自动自签”；不要只修一个文件就宣称整个构建通过。完整脚本与错误对照见 [references/pitfalls.md](references/pitfalls.md)。

## 长任务与常驻服务

单条命令大约 30 秒就会超时（安装 bottle、`pub get`、`dart compile` 都可能超）。于是：

```sh
setsid nohup <long-cmd> > ~/tmp/job.log 2>&1 &
```

然后**过一阵单独开一条命令**看 `~/tmp/job.log`，不要在同一条命令里 `sleep` 等结果——命令超时会把输出一起丢掉。

起本地服务同样处理，并且一定要用 `curl` 打一次真实响应来验收，而不是只看到 "listening" 就报成功：

```sh
setsid nohup <server> > ~/tmp/serve.log 2>&1 &
# 稍后：
curl -s -m 6 -o /dev/null -w "http=%{http_code}\n" http://127.0.0.1:PORT/
pkill -f "<process signature>"   # 收尾
```

## 本机构建与安装 HAP

纯 ArkTS 测试工程的构建、签名、`hdc install -r`、`aa start` 已在本机实测通过。`install -r` 只覆盖安装，不会启动，也不证明功能；必须查签名产物、版本、启动结果和实际功能。完整环境与命令见 [references/hap-build-install.md](references/hap-build-install.md)。

正在使用的应用不要拿来试覆盖；签名不匹配可能需要卸载，并丢失登录数据。先用独立测试工程。

## 交付前必须验证

- 声称"能跑"之前，贴出**真实输出**：`--version`、退出码、`http=200`、记录数、日志行。
- 报错原样保留（`Permission denied` / `failed to map segment from shared object` / `Operation not permitted` / `core dumped` 分别对应完全不同的原因，不要混为一谈）。
- 环境本身有问题时（二进制架构不对、分区不许执行），直接说明卡点并给出下一步，不要把源码审查说成"验证通过"。

## 持续更新

这份技能是活的。每次在这台机器上踩到新坑：

1. 复现一次，记录**原始报错 + 根因 + 可行解法**；
2. 写进 `references/pitfalls.md` 的表格，按"报错关键词"索引；
3. 能改变做事方式的（比如某工具突然有了 musl 版），同步更新 `references/toolchain.md` 和本文的表格；
4. 不要把一次性猜测写成结论——只写自己真正跑通的路径。
