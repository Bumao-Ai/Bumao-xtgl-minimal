# Bumao XTGL · Minimal

![license](https://img.shields.io/badge/license-Apache--2.0-blue)
![python](https://img.shields.io/badge/python-3.12%2B-blue)
![rules](https://img.shields.io/badge/rules-0-lightgrey)
![checks](https://img.shields.io/badge/checks-28-brightgreen)
![runtime](https://img.shields.io/badge/runtime-stdlib%20only-informational)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/Bumao-Ai/badge.svg)](https://hub.xerj.org/contributors/Bumao-Ai)

> **Version** — the application version is `0.35`; the corresponding release tag is `v0.35`.
> **版本** — 应用内版本为 `0.35`，对应的发布版本标签为 `v0.35`。

A minimal Bumao XTGL skeleton with 28 structural checks and no predefined rules. Add your own rules and run everything with the Python standard library—no third-party packages required.

**What it is** — the smallest edition: structure and verdict engine, no rules.
**Who it's for** — people who already have rules of their own and only want the machinery.
**What it solves** — the cost of building a compliance skeleton from zero.

![check --strict](docs/screens/check-terminal.png)
*Example of an authorization failure: when no qualifying authorization record is present, `A10` returns `DENY` and the check exits with a failure.*

## Current version v0.35 — what this release brings

- **28 structural checks and a minimal verification engine.**
- Add your own rules without starting the project structure from scratch.
- Uses only the Python standard library and runs locally without a cloud service.
- Application version `0.35` corresponds to release tag `v0.35`.
- Internal-only information is not included. Use the commands below to verify your own copy.

## Quick start (30 seconds)

```bash
git clone -b v0.35 https://github.com/Bumao-Ai/bumao-xtgl-minimal.git
cd bumao-xtgl-minimal/10_rac
python BumaoXTGL_Minimal_v01.py whoami
python BumaoXTGL_Minimal_v01.py check --strict   # exit code is the verdict
```

Add your rules by dropping chapter files into `10_rac/` and following the loader in `rules_db.py`; `render.py` regenerates the views. `zero_rules` is declared in `00_meta/meta.json`, so the skeleton passes without inventing content.

Download the `v0.35` release from the Releases page and verify the archive against `SHA256SUMS`.

## Verification

| Item | Value | How to verify |
|---|---|---|
| Commits at `v0.35` | 36 | `git rev-list --count v0.35` |
| Rules | 0; add your own | `00_meta/meta.json` |
| Structural checks | 28 | Final result of `check --strict` |
| Reverse test cases | 5 | `10_rac/tests/test_reverse.py` |
| Defect records | 2 sanitized examples | `30_taizhang/quexian_taizhang.txt` |
| Adapter test cases | 10 | `10_rac/tests/test_pretool.py` |
| Repository tags | 16 | `git tag` |
| Changelog | [CHANGELOG.md](CHANGELOG.md) | — |

`A10` requires an authorization record that matches the current contract change. Without a qualifying record, it returns `DENY` and the run fails. The released package includes the records used for its verification; replacing them with an empty template intentionally changes the result to a failure.

## 中文

- **是什么**：不预置规则的最小版本，提供项目结构和验证引擎。
- **给谁用**：已有自己的规则，只需要结构、检查和结果判定功能的人。
- **解决什么**：省去从零搭建规则目录、视图和检查流程的工作。

使用上方命令即可开始。没有符合条件的授权记录时，`A10` 会明确拒绝并返回失败；这是一项授权检查，不会被自动豁免。

## Architecture

```mermaid
flowchart TB
  M[00_meta/meta.json<br/>zero_rules declared] --> E[10_rac engine]
  E --> R[rules/ · your chapters]
  E --> K[kernel/bumao_core]
  E --> V[20_view text views]
  K --> C{ALL PASS / FAIL}
  R --> C
```

## What gets checked

| Group | Checks | What it proves |
|---|---|---|
| Source structure | A1–A11, A13 | loader runs, IDs unique, blocks contiguous, references resolve, no empty clauses, entry compiles |
| Authorization | A10, A13 | approval ledger and quoted authorization; without a ledger → explicit **DENY** (FAIL), not a waiver |
| Kernel gates | G01–G09 | metadata present, valid semantic version, parseable rule files, unique and consistent IDs, clause shape, blocks, references |
| Views and guards | G10–G16 | views in sync, version injected, render idempotent, L3/L4 guards and adapter behave, reverse fixture detected |

Total: 12 structure checks + 16 kernel checks = **28 checks**.

## Layout

![Shipped tree](docs/screens/layout.png)
*Real tree of the shipped repository.*

```
00_meta/      meta.json (zero_rules, version)
10_rac/       engine entry, render.py, rules_db.py, rules/
20_view/      generated views
30_taizhang/  ledgers and baselines
90_lishi/     history
kernel/       bundled bumao_core
docs/screens/ screenshots used in this README
```

## Docs / License

- Changelog: [`CHANGELOG.md`](CHANGELOG.md)
- Contributing: [`CONTRIBUTING.md`](CONTRIBUTING.md) · DCO: [`DCO`](DCO)
- Security: [`SECURITY.md`](SECURITY.md)
- License: Apache-2.0, see [`LICENSE`](LICENSE)
- Trademark boundary: [`TRADEMARK.md`](TRADEMARK.md)

Copyright 2026 Bumao

---

# Bumao XTGL · Minimal（中文）

![license](https://img.shields.io/badge/license-Apache--2.0-blue)
![python](https://img.shields.io/badge/python-3.12%2B-blue)
![rules](https://img.shields.io/badge/rules-0-lightgrey)
![checks](https://img.shields.io/badge/checks-28-brightgreen)
![runtime](https://img.shields.io/badge/runtime-stdlib%20only-informational)

> **版本** — 应用内版本为 `0.35`，对应的发布版本标签为 `v0.35`。

Bumao XTGL 的最小骨架：提供 28 项结构检查，不预置规则，只使用 Python 标准库。适合希望编写自己规则集的用户。

**是什么** — 最小版本：提供项目结构和判定引擎，不预置规则。
**给谁用** — 已有自己的规则，只需要检查与判定机制的人。
**解决什么** — 省去从零搭建规则目录和检查流程的工作。

![check --strict](docs/screens/check-terminal.png)
*授权检查失败的示例：没有符合条件的授权记录时，`A10` 会明确拒绝，检查以失败状态退出。*

## 当前版本 v0.35 — 本版带来什么

- **28 项结构检查和最小验证引擎。**
- 可以添加自己的规则，无需从零搭建项目结构。
- 只使用 Python 标准库，在本地运行，不依赖云服务或第三方软件包。
- 应用内版本 `0.35` 对应发布版本标签 `v0.35`。
- 不包含内部专用信息；可使用下方命令验证自己的副本。

## 快速开始（30 秒）

```bash
git clone -b v0.35 https://github.com/Bumao-Ai/bumao-xtgl-minimal.git
cd bumao-xtgl-minimal/10_rac
python BumaoXTGL_Minimal_v01.py whoami
python BumaoXTGL_Minimal_v01.py check --strict   # 退出码即结论
```

将规则章节文件放入 `10_rac/`，并按照 `rules_db.py` 的加载方式组织；运行 `render.py` 重新生成视图。`00_meta/meta.json` 中的 `zero_rules` 声明表示默认不带规则，因此空骨架也可以执行检查。

从发布页面下载 `v0.35`，并使用 `SHA256SUMS` 校验压缩包。

## 核验信息

| 项目 | 内容 | 验证方式 |
|---|---|---|
| `v0.35` 的提交数 | 36 | `git rev-list --count v0.35` |
| 规则 | 默认 0 条，由你添加 | `00_meta/meta.json` |
| 结构检查 | 28 项 | `check --strict` 的最终结果 |
| 反向测试用例 | 5 个 | `10_rac/tests/test_reverse.py` |
| 缺陷记录 | 2 条已去除敏感信息的示例 | `30_taizhang/quexian_taizhang.txt` |
| 适配器测试用例 | 10 个 | `10_rac/tests/test_pretool.py` |
| 仓库版本标签 | 16 个 | `git tag` |
| 变更记录 | [CHANGELOG.md](CHANGELOG.md) | — |

`A10` 需要与当前接口变更相符的授权记录。没有符合条件的记录时，它会明确拒绝，本次运行失败。发布包包含该版本验证所需的记录；如果将其替换为空白模板，检查会按预期失败。

## 架构

架构与上方图示一致：`00_meta/meta.json` 声明配置，`10_rac` 读取你添加的规则文件，检查引擎调用 `kernel/bumao_core` 并生成文本视图，最后给出通过或失败的结果。

## 检查什么

| 类别 | 检查项 | 检查内容 |
|---|---|---|
| 规则文件结构 | A1–A11、A13 | 加载器可运行、标识唯一、块连续、引用可解析、无空条款、入口可编译 |
| 授权 | A10、A13 | 授权记录及其引用；没有记录表时明确拒绝并判定失败，不会自动豁免 |
| 内核检查 | G01–G09 | 元数据存在、版本号符合语义化规范、规则文件可解析、标识唯一且一致、条款格式、内容块和引用正确 |
| 视图与保护检查 | G10–G16 | 视图保持同步、版本自动写入、重复渲染结果一致、L3/L4 保护检查与适配器行为、反向样本可检出 |

合计：12 项结构检查 + 16 项内核检查 = **28 项检查**。

## 目录

![随版本提供的目录树](docs/screens/layout.png)
*本仓库真实的目录树。*

```text
00_meta/      meta.json（zero_rules、version）
10_rac/       引擎入口、render.py、rules_db.py、rules/
20_view/      生成的视图
30_taizhang/  记录表与基线
90_lishi/     历史
kernel/       随版本提供的 bumao_core
docs/screens/ 本文用到的截图
```

## 文档与许可

- 变更记录：[`CHANGELOG.md`](CHANGELOG.md)
- 参与贡献：[`CONTRIBUTING.md`](CONTRIBUTING.md) · DCO：[`DCO`](DCO)
- 安全策略：[`SECURITY.md`](SECURITY.md)
- 许可：Apache-2.0，见 [`LICENSE`](LICENSE)
- 商标边界：[`TRADEMARK.md`](TRADEMARK.md)

Copyright 2026 Bumao
