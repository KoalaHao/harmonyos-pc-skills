# harmonyos-pc-skills

鸿蒙电脑（HarmonyOS PC / 2in1）上工作的技能包，给 Cortex 里的其他 bot 用。

## 内容

```
skills/harmonyos-pc-work/
├── SKILL.md                    # 三条铁律、环境探测、现状表、长任务、验收要求
└── references/
    ├── toolchain.md            # Harmonybrew / git / gh / node / Dart 实测安装步骤
    └── pitfalls.md             # 报错关键词 → 真因 → 解法
```

## 已实测的环境

| 项 | 值 |
| --- | --- |
| 内核 / 架构 | HongMeng Kernel 1.13.0 / aarch64 |
| C 库 / 用户态 | musl / Toybox |
| 包管理 | Harmonybrew（tap: harmony/ohos），只有 `arm64_ohos` 瓶装 |
| git | 2.56.1（brew） |
| gh | 2.106.0，登录 KoalaHao |
| node | 26.13.1（brew） |
| Dart | 3.14.0 `ohos_arm64`（oh-flutter 发布件） |

## 怎么让别的 bot 用上

仓库：`https://github.com/KoalaHao/harmonyos-pc-skills`（public，默认分支 `main`）。Cortex 的技能导入只认「有 GitHub SKILL.md 来源的目录」，所以要公网可访问。

已登记为 Skill Hub 的一个技能源（`id: koala-harmony`），导入方式：

```
skill_search  provider=koala-harmony  query=HarmonyOS
POST /bots/{id}/skills/import  {"provider":"koala-harmony","id":"harmonyos-pc-work"}
```

已分配给：鸿蒙工程师 · 江砚舟、白鹿、陈砚秋、沈砚舟、像素城主、陈砚唐。

更新技能：改完 `SKILL.md` 或 references，提交推送后重新导入一次，会覆盖该 bot 里的副本。

## 维护规则

只写真正跑通的路径。每次在这台机器上踩到新坑，先复现一次，把原始报错、根因、解法补进 `references/pitfalls.md` 的表格，再考虑是否改动 SKILL.md 的主流程。
