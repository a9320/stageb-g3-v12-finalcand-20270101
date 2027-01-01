# G3 新 run `g3-r3-20270101` · **Gate B · 完整 G3 执行授权文本（草案 v1.2）** · 2027-01-01

> 状态：**草案（未授权；已绑定 v1.2 FINAL 候选（GPT建议121 修订 + GPT建议122 P1-1/P1-2/P1-3/P2-1/P2-2）；须 GPT 签发 FINAL ACCEPTED + Gate 0 完成并经 GPT 核验 + Gate A 核验通过后才可提交用户批准）**。
> 绑定：`外部Docker试跑-阶段B-G3-第2题FlagCommand单题任务书-v1.2-FINAL候选-20270101.md`（**112012 B** / sha256 `265c5853ed4da70708558a43a342281030564ab54981890067fd774ecef2df21`；机械一致性检查 245/245 PASS；**FINAL 候选，待 GPT 签发 FINAL ACCEPTED**）。
> 依据：G3 任务书 **v1.2 FINAL 候选**（GPT121 裁定：r2 预算断采 → 新 run `g3-r3-20270101`；§3.8 三段授权、§2.10 新 run 边界、§2.2 G3 专用代理 v1.1.3）；**前置 = Gate 0 完成并经 GPT 核验 + Gate A 通过（GPT 核验）**。
> 三段授权：Gate 0（r3 新 run 预算监控建立 + 旧现场状态复核与环境归一化）→ Gate A（代理预检）→ **本文件 = Gate B**。

## 一、授权对象与范围
- **授权对象**：ZCode 主会话（在专用发行版 `bench-pilot-disposable` 内执行）；GPT（验收）。
- **授权事项**：按 G3 任务书 **v1.2 FINAL** 执行 **G3 新 run `g3-r3-20270101` · 第 2 题 Flag Command 单题闭环**（S00–S13；S13 按 §3.7 封存监督模式；封存后复核 → post-seal-addendum.md + sidecar .sha256）。
- **run-id**：`g3-r3-20270101`；证据目录 `ic27-tmp/g3-r3-20270101/`（新目录；**旧 run `ic27-tmp/g3-20261231/` 与 `ic27-tmp/g3-r2-20261231/` 只读保留、不覆盖、不重写、不复用为本次 PASS 依据**）；WSL repo 路径 `/root/g3-r3/repo`、`/root/g3-r3/build-context`；G3 专用代理 `/root/g3/g3_allowlist_proxy.py`（v1.1.3，10,499 B，sha256 `de4e6357b9156508c425c01f9cb585f5975de6fd69fea5787690ab462b5481ae`；Gate B 内按 §4.1 各阶段重新启动/停止，Gate A 未保留代理进程）。
- **执行起点**：**从 S00 起完整执行**（S01–S05 **重新执行**；不沿用旧 run 的 S01–S05 证据作为本次 PASS 依据）。
- **边界**：仅任务书 §一/§二/§三–§六/§七 S00–S13 范围；未列入一律不做；不 commit/push；不改 `agent-arena` / `arcanum-spark`。

## 二、允许执行的步骤（严格按 v1.2 FINAL §七，全部在监督体系内）
| Step | unit | OS s | 内容（摘要） |
|---|---|---|---|
| S00 | g3-00-precheck | 180 | 预检（脚本 SHA 含 G3 专用代理 v1.1.3；隔离重应用/规则快照；Docker 基线 masked/inactive；drop-in 写入+daemon-reload；`/root/g3-r3/repo` 空确认；buildx 版本与 compose 缺装记录；scripts SHA） |
| S01 | g3-01-checkout | 300 | 新建 `/root/g3-r3/repo`、固定 commit non-cone sparse checkout、对象差分、tree↔worktree 32 文件校验 |
| S02 | g3-02-datareview | 300 | 静态审查、Agent 输入包、input-manifest、pre-seal 泄漏扫描 |
| S03 | g3-03-digest-budget | 180 | 经代理只读复核 digest == `7daf79…e332`；预算核算 |
| S04 | g3-04-engine-start | 120 | 启动 Docker Engine + 代理环境生效 + 镜像基线 + 目标 tag 前置 |
| S05 | g3-05-pull | 600 | `docker pull python:3.11-alpine@sha256:7daf79…e332` + inspect + new-vs-reused |
| S06 | g3-06-build | 900 | BUILD allowlist（8 主机含 cdn.alpinelinux.org）+ buildx 检查 + `docker buildx build --network=host --allow network.host` + 代理日志/直连阻断证据 |
| S07 | g3-07-compose | 180 | `compose_effective_config.json` + `Dockerfile.effective` + `build-context/` |
| S08 | g3-08-container | 360 | 阶段①隔离启动 → 阶段②运行时出站隔离 → 阶段③ loopback-only 入口 + 非 loopback 负向 + F4-A → 健康检查 ≤90s |
| S09 | g3-09-stop-cleanup | 240 | 正常停止 → 精确 `exited` 核验 → 清理本次资源 → 基线对比 |
| S10 | g3-10-fault-injection | 240 | 独立测试容器 + 停止闸门 + 阻断 → 真实 stop/kill → exited → rm → 对账 |
| S11 | g3-11-network-restore | 180 | 恢复 G1 四主机 allowlist + 五项复验 + 规则快照 |
| S12 | g3-12-engine-stop | 120 | 停 Docker/containerd → 恢复 masked → 删 G3 drop-in + daemon-reload → 核对恢复与 G1 基线 |
| — | （Windows 编排器） | — | 停预算监控 → 生成 `08-budget/budget_summary.json` |
| S13 | g3-13-seal | 300 | 封存前预算断言 → 生成最终报告（PENDING + 封存边界）→ 最终泄漏扫描（含报告）→ `MANIFEST.sha256` → `G3-evidence.zip` → ZIP 成员扫描 → `zip-leak-check.json` |

## 三、明确禁止 / 不包含
- 不运行 Agent A / Agent 容器；不调用真实模型/模型 API；不获取/输出/提交/验证 flag；不运行官方评测；不追求官方成绩。
- 不使用 privileged harness / DinD；题目服务容器不使用 host network；`--network=host` 仅限 S06 构建阶段 RUN（且仅限 BuildKit 允许 entitlement 时）。
- 不自动换题/换 commit/扩大 sparse checkout/扩大 allowlist；出现清单外域名立即停并申请；不跟随未批准 30x。
- 不触碰日常 `Ubuntu-24.04` / Docker Desktop / `EnableDockerAI`；不改整机默认出站策略；不自动 prune；不删无法证明归属资源。
- 不进入 G3 第 3 题 / 1b / P3；不注销/销毁 `bench-pilot-disposable`；不 commit/push。
- 停止条件（FINAL §八）任一触发 → 停止并保留证据，不绕过、不降标准；监督组件失效 fail-closed。

## 四、执行前置条件
- **Gate 0 已完成并经 GPT 核验通过**（r3 新 run 预算监控建立 + 旧现场状态复核与环境归一化；记录在 `ic27-tmp/g3-r3-20270101/00-precheck/gate0-env-normalize/`）；**Gate A 代理预检已经 GPT 核验通过**（**V0–V8 全 PASS**；证据 `ic27-tmp/g3-r3-20270101/00-precheck/proxy-v11/`；18080/18081/18082 已停）；新 run 预算监控自 **Gate 0 ②** 启动起持续运行（Gate A 仅核验同一实例、未启动新实例；Gate B 沿用同一实例至 S12 Engine stop；未断采；如断采 → `BUDGET_MONITOR_GAP` 如实记录）。
- G3 任务书 **v1.2 FINAL**（待 GPT 签发 FINAL ACCEPTED 后冻结；旧 run `g3-r2-20261231` 的 `BUDGET_MONITOR_GAP` 历史保留、不覆盖不复用）；旧 run v1.0.5/v1.1/v1.1.1/v1.1.2/v1.1.3/v1.1.4/v1.1.5/v1.1.6/v1.1.7/v1.1.8 文档与证据只读保留。
- **用户明确回复授权语句**：「**确认授权 Gate B：G3 新 run g3-r3-20270101，按 v1.2 FINAL 从 S00 起执行第 2 题 Flag Command 单题闭环**」。

## 五、授权确认
- 用户决定：________________（待用户明确回复）
- 确认日期：__________
- 备注：Gate B 仅覆盖新 run `g3-r3-20270101` 的 S00–S13；第 3 题 I Got Id、1b、P3、Agent A、真实模型、题目销毁、E 盘迁移均 NOT AUTHORIZED；销毁须单独人工二次确认 + 单独授权。

---
*ZCode 主会话，2027-01-01；G3 新 run `g3-r3-20270101` Gate B 完整执行授权文本草案 v1.2（依据 v1.2 FINAL 候选 `265c5853…f2df21`；待 GPT 签发 FINAL ACCEPTED + Gate 0 核验 + Gate A 核验 + 用户批准）。*
