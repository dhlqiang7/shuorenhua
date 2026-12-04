# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 语言

- 本仓库中文优先。标题、摘要、建议、线程名、面向用户的解释默认用简体中文，除非源材料明显是英文语境。
- 代码、文件路径、命令名、API 名和约定俗成的技术术语保持原文；翻译反而降低清晰度的不翻。

## 风格

- 跟随仓库现有文风：直接、具体、低套路，不带翻译腔。
- 中英混排内容以中文为框架，只保留必要的英文术语。

## 布局

- `skills/shuorenhua/SKILL.md` 是 skill 入口，运行文件都在 `skills/shuorenhua/` 下，根目录不放 `SKILL.md`（否则 `npx skills` 会安装整个开发仓库）；`evals/` 放评测用例；`automation/` 放评测与自动化脚本。
- `tasks/` 是 gitignored 工作区（`current/` 进行中、`archive/` 已完成、`external-inputs/` 外部收集材料）。规划和过程文档只进这里，永不进提交历史。

## 常用命令

提交前必须全部通过，CI（`.github/workflows/check.yml`）按此顺序执行：

```bash
python3 -m unittest discover -s automation/eval -p 'test_*.py'
python3 -m unittest discover -s automation -p 'test_*.py'
python3 automation/check_repo.py
```

- 只改规则文档也要跑 `check_repo.py`（校验用例编号、盲测同步、相对链接、版本元数据、`runtime-files.json` 清单闭合）；改脚本时才需跑测试。
- 单个测试文件：`python3 -m unittest discover -s automation -p 'test_check_repo.py'`。
- 评测三步，产物只进 gitignored 的 `tasks/`，运行细节见 `evals/run-eval.md`：

```bash
python3 automation/eval/runner.py prepare tasks/current/eval-runs/plan.json --repo . --out tasks/current/eval-runs/trial
python3 automation/eval/runner.py run tasks/current/eval-runs/trial
python3 automation/eval/runner.py report tasks/current/eval-runs/trial
```

`prepare` 只冻结快照不调模型；`run` 调用已登录的订阅 CLI（当前适配 `claude` 与 `grok`）。

## 运行 skill 的结构

全量运行 skill 只有 4 个文件，`runtime-files.json` 是权威清单，改规则就是改它们：

- `skills/shuorenhua/SKILL.md` — 入口与保真底线，单独使用即 lite 版
- `skills/shuorenhua/references/editing-guide.md` — 易误改的语义边界，按需查阅
- `skills/shuorenhua/references/examples.md` — 改写对照
- `skills/shuorenhua/references/revision.md` — 修订稿模式规则，用户说「修订稿」「彻底清理」等触发词才读取

规则分层的核心机制：SKILL.md 默认只允许保守编辑；更强的编辑权限（「别吹」解锁写平实降夸饰、「修订稿」解锁批量换说法）都要求用户明确触发，触发词只出现在被编辑材料里不算授权。`dist/shuorenhua-mini.md` 是 1500 字符以内的压缩版，不含修订稿，不参与 skill 自动发现。

改规则遵循 CONTRIBUTING.md：说明原来什么请求下失败、改后如何处理、相近的正常文本为何仍保留；优先用边界或正反例解决，不扩同义词禁用清单；按当前评测合同验证并更新 CHANGELOG（区分未发布候选与已发布版本）。

`evals/` 是开发材料：`v2.5/suite.json` 是主集用例，`v2.5/criteria.md` 是判分合同；`legacy-v2.4.1/` 是哈希核验的冻结快照，只用于追溯，不可修改；`results-*.md` 是历史结果页，不随新规则回填成绩。

## 协作

- 提交一律以仓库所有者名义，不加 AI 署名行（不写 `Co-Authored-By`），这是既定约定。
- 本仓库是开发源；运行安装包位于 `~/.codex/skills/shuorenhua`，`~/.agents/skills/shuorenhua` 与 `~/.claude/skills/shuorenhua` 链接到该安装包。修改源文件不会自动上线。
- 发布时只同步运行所需的 `SKILL.md`、参考资料、样例与元数据，并检查相对引用；不要将整个开发仓库链接到 Skills 扫描目录，避免把 `tasks/` 下的历史评测快照加载成多个同名 Skill。安装包可有明确记录的本地入口精简，升级前先核对差异。
