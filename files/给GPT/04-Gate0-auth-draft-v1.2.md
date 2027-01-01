# G3 新 run `g3-r3-20270101` · **Gate 0 · 新 run 预算监控建立 + 旧现场状态复核与环境归一化授权文本（草案 v1.2）** · 2027-01-01

> 状态：**草案（未授权；已绑定 v1.2 FINAL 候选（GPT建议121 修订 + GPT建议122 P1-1/P1-2/P1-3/P2-1/P2-2）；待 GPT 签发 FINAL ACCEPTED + 用户明确批准）**。
> 绑定：`外部Docker试跑-阶段B-G3-第2题FlagCommand单题任务书-v1.2-FINAL候选-20270101.md`（**112012 B** / sha256 `265c5853ed4da70708558a43a342281030564ab54981890067fd774ecef2df21`；机械一致性检查 245/245 PASS；**FINAL 候选，待 GPT 签发 FINAL ACCEPTED**）。
> 依据：G3 任务书 **v1.2 草案**（GPT121 裁定：r2 预算监控断采 `BUDGET_MONITOR_GAP` 成立 → 新 run `g3-r3-20270101`；§3.8 三段授权）；**新 run 预算监控启动在 Gate 0 第 1–2 步（先创建并核验新 EV 预算目录 → 启动新 run Windows 预算监控 → 首样本 `ts` 新鲜 ≤10s → 才执行任何 Gate 0 WSL 操作）**；Gate A 只核验同一监控实例仍运行、不得再启动第二个监控实例；Gate B 沿用同一实例至 S12；Gate 0 完成后先交 GPT 核验再进 Gate A。
> 三段授权顺序：**本文件 = Gate 0** → Gate A（代理预检）→ Gate B（完整 G3）。
> （引用记录，不部署：G3 专用代理 v1.1.3，10,499 B，sha256 `de4e6357b9156508c425c01f9cb585f5975de6fd69fea5787690ab462b5481ae`——部署/核验属 Gate A。）

## 一、授权对象与范围
- **授权对象**：ZCode 主会话（在专用发行版 `bench-pilot-disposable` 内执行 + Windows 侧预算监控启动）；GPT（核验）。
- **授权事项（仅 Gate 0，严格按序；不启动任何 Docker/代理/测试）**：
  1. **① 创建并核验新 EV 的预算目录**：新建 `ic27-tmp/g3-r3-20270101/08-budget/`（空目录；核验无旧样本/无残留预算文件）。
  2. **② 启动新 run Windows 预算监控**（任务书 §2.9 命令，新 EV 路径；记录 PID/启动时间/命令行/FILETIME）：确认首样本 `ts` 新鲜 ≤10s；此后持续运行（Gate A 只核验、不再启动新实例；Gate B 沿用至 S12）。
  3. **②→③ 之间（WSL 发行版启动后、任何 Gate 0 WSL 操作前，§2.2）**：`bench-pilot-disposable` 已随宿主重启（2027-01-01 11:57:37）停止 → 首条 WSL 操作触发启动后，立即按 §2.2 ①：核脚本 SHA → `g1c_apply_isolation.sh` → 六项隔离复验 PASS，并记录证据（`$EV/00-precheck/gate0-env-normalize/`）；未 PASS 不得继续任何 WSL 操作（`BLOCKED_ENV`）；**含 G3 专用代理 SHA 核验处置（GPT122 P1-3）**：`/root/g3/g3_allowlist_proxy.py` 存在且 sha256 精确等于 `de4e6357b9156508c425c01f9cb585f5975de6fd69fea5787690ab462b5481ae` → 通过并继续；缺失、不可读或 SHA 不符 → `BLOCKED_ENV`，停止 Gate 0，不得在 Gate 0 内部署、修复或覆盖。
  4. **③ 识别 keepalive（若存在；GPT110 P0-1）**：查明身份、用途与自动重启行为（pid、cmdline、starttime、父进程/来源、是否定时任务/服务/看门狗、是否会拉起或重启 docker/containerd），全部记录入证据；**若不存在 → 如实记录 NOT FOUND（宿主重启后预期无）**；若存在且可能自动重启 Docker Engine → 必须暂停并交用户/GPT 决定，不得自行终止或禁用；**不直接杀**。
  5. **④ 旧 run（r2）预算监控状态复核 + r2 `BUDGET_MONITOR_GAP` 事件落盘 + r2 EV 只读封存（GPT121 问题①）**：
     - (a) 复核 r2 预算监控 PID 18552 不存在（`Get-Process -Id 18552` = NOT_FOUND 且无 cmdline 含 `g1e_budget_monitor.py` 的 python 进程）；**若该 PID 存在** → 按 v1.1.8 Gate 0 ④ 同款身份核验（ExecutablePath / Name / ProcessName / PID / 完整命令行 / 启动时间；对照 r2 记录 `proc_start_utc_filetime=134431996576110310`、`--log`/`--state` 指向 `ic27-tmp/g3-r2-20261231/08-budget/`）；任一字段无法读取或不符/无法确认/被复用 → `BLOCKED_ENV`，不得停止该 PID；**注（GPT122 P2-2）：PID 数字本身不是进程身份；只有完整身份与 r2 记录相符，才认定为旧 r2 监控进程；若 PID 已被其他进程复用，不得停止该进程，按 `BLOCKED_ENV` 保留证据并交用户/GPT 裁定**；
     - (b) 在 r2 EV `ic27-tmp/g3-r2-20261231/08-budget/` **新增独立事件文件 `BUDGET_MONITOR_GAP.json`**（event/type=`BUDGET_MONITOR_GAP`；run_id=`g3-r2-20261231`；last_sample_ts=`2026-12-31T23:21:09.344735+08:00`；last_sample_index=875；last_sample_pid=18552；monitor_process_start_utc_filetime=134431996576110310（来源=旧 r2 监控进程身份记录 `proc_start_utc_filetime`；**非样本采样时间，不得记作 last_sample_FILETIME**）；Windows LastBootUpTime=`2027-01-01 11:57:37`；发现时间；断采窗口起点（最后有效样本之后）至发现时间（注明停止时刻未知/断采起点按最后有效样本之后界定）；原因=宿主重启后原监控进程终止且未自动恢复；证据文件路径与 SHA-256；裁定：r2 的 S-4 与验收⑫ 不得 PASS）；
     - (c) 旧 `budget_samples.jsonl`（sha256 `72675e026cbbdc8cea91bef5d2b1821293170e1e796919d08ad166f4f8818481`）与 `budget_state.json` 原样保留，不得覆盖/删除/重写；确认 **r2 EV 中既有文件全部保持原样；仅在 ④(b) 获准新增一次独立 `BUDGET_MONITOR_GAP.json`；除此之外不修改、覆盖、删除或重写任何 r2 文件**。
  6. **⑤ Docker Engine 基线复核（r2 Gate 0 已 stop+masked 并删 drop-in；以复核为主）**：`systemctl is-active docker.socket docker.service containerd.service` 预期均 inactive；`systemctl is-enabled` 预期均 masked；`/etc/systemd/system/docker.service.d/10-g3-proxy.conf` 预期不存在；`ps -eo pid,comm,args | grep -Ei 'dockerd|containerd' | grep -v grep || echo none` 预期 none；`docker info` 预期失败；与 G1 基线对比 MATCH；**若发现 Engine running/active 或 mask 丢失** → 按 v1.1.8 ⑤ 同款有序停止+mask（记录 stop 前 `systemctl show docker.service -p Environment` → `systemctl stop docker.socket docker.service containerd.service` → `is-active` 均 inactive → `systemctl mask docker.socket docker.service containerd.service` → `is-enabled` 均 masked）；drop-in 若存在 → 仅当精确路径 `/etc/systemd/system/docker.service.d/10-g3-proxy.conf`、普通文件、sha256 == `95660f16e1d49cf1be685c87198b9f61865d12694ac04c4fbf0d9c00583f9da7`（150 B）、内容 == 4 行预期、来源可确认 → 才删除并 `systemctl daemon-reload`，否则 `BLOCKED_ENV` 不得删。另核验 `/root/g3/g3_allowlist_proxy.py`：存在且 sha256 精确等于 `de4e6357b9156508c425c01f9cb585f5975de6fd69fea5787690ab462b5481ae`（预期为 r2 Gate A 部署的 v1.1.3，10,499 B）→ 只读核验通过并继续；**若缺失、不可读或 SHA 不符 → `BLOCKED_ENV`，停止 Gate 0，不得在 Gate 0 内部署、修复或覆盖**（代理部署/复用处置属 Gate A）；**Gate 0 不启动代理**。
  7. **⑥ 新 run 环境归一化**：确认代理已停（**代理停止态检查 §2.2 ③**：18080/18081/18082 无监听；WSL 侧 + Windows 侧 netstat 均记录入证据）、`/root/g3-r3/` 尚不存在（`/root/g3-r2/` 亦应不存在——r2 未进入 S01；若存在 → 记录并判断归属，不能证明归属 → `BLOCKED_ENV`）、新 EV `ic27-tmp/g3-r3-20270101/` 已建；基础网络隔离检查 §2.2 ① 已在 ②→③ 完成；**Gate 0 不做代理运行态检查（不要求 18080 正在监听）**。
  8. **⑦ 证据交 GPT 核验**：证据输出 `ic27-tmp/g3-r3-20270101/00-precheck/gate0-env-normalize/`（命令/输出/时间/退出码 + ①～⑥ 预算目录核验/监控启动/首样本新鲜度/§2.2 复验/r2 GAP 事件落盘/r2 EV 封存/Engine 基线复核/keepalive 检查），写 `gate0-summary.md`；**完成后先交 GPT 核验**，通过后才可进入 Gate A。
- **run-id**：`g3-r3-20270101`；证据目录 `ic27-tmp/g3-r3-20270101/`（新目录）。旧 run `ic27-tmp/g3-20261231/`、`ic27-tmp/g3-r2-20261231/` 只读不动（r2 仅允许 ④(b) 新增事件文件）。

## 二、明确禁止（Gate 0 不含）
- **不启动 Docker Engine**、不拉取/构建镜像、不创建容器、不运行 Agent/模型、不部署代理副本、不启动任何代理、不运行 V0–V8 验证、不执行 S00–S13、不重试 S06、不进入 S07。
- 不改冻结代理（`/root/g2/…`、`/root/g1/…`）、不改 v1.0.5/v1.1/v1.1.1/v1.1.2/v1.1.3/v1.1.4/v1.1.5/v1.1.6/v1.1.7/v1.1.8/v1.2 文档、不改旧 run 证据（r2 仅允许 ④(b) 新增 `BUDGET_MONITOR_GAP.json`）、不扩大 allowlist、不改隔离规则。
- 不碰每日 `Ubuntu-24.04` / Docker Desktop / `EnableDockerAI`；不注销/销毁 `bench-pilot-disposable`；不 commit/push（除经确认的 GitHub 交付包）。

## 三、停止条件
- 任一步失败/输出不符 / keepalive 可能自动重启 Docker / drop-in 核对不符 / r2 PID 18552 存在且身份不符 → 停并保留证据（`BLOCKED_ENV` 口径），不绕过、不删除。

## 四、授权确认
- 用户决定：________________（待用户明确回复：**「确认授权 Gate 0：r3 新 run 预算监控建立与旧现场状态复核」**）
- 确认日期：__________
- 备注：Gate 0 完成后须先交 GPT 核验，再另行 Gate A 授权（代理预检）与 Gate B 授权（完整 G3）。

---
*ZCode 主会话，2027-01-01；G3 新 run `g3-r3-20270101` Gate 0 授权文本草案 v1.2（依据 v1.2 FINAL 候选 `265c5853…f2df21`；待 GPT 签发 FINAL ACCEPTED + 用户明确批准）。*
