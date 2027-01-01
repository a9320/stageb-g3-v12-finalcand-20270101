# G3 新 run `g3-r3-20270101` · **Gate A · 代理预检授权文本（草案 v1.2）** · 2027-01-01

> 状态：**草案（未授权；已绑定 v1.2 FINAL 候选（GPT建议121 修订 + GPT建议122 P1-1/P1-2/P1-3/P2-1/P2-2）；待 GPT 签发 FINAL ACCEPTED + Gate 0 核验通过 + 用户明确批准）**。
> 绑定：`外部Docker试跑-阶段B-G3-第2题FlagCommand单题任务书-v1.2-FINAL候选-20270101.md`（**112012 B** / sha256 `265c5853ed4da70708558a43a342281030564ab54981890067fd774ecef2df21`；机械一致性检查 245/245 PASS；**FINAL 候选，待 GPT 签发 FINAL ACCEPTED**）；规格 `G3-专用代理副本-规格与验证计划-v1.2-20270101.md`（9,886 B / sha256 `0f98a1ed2d1e07798e56e44e94020045ce48dfddfd73a0328ef5178f07001271`）。
> 依据：G3 任务书 **v1.2 FINAL 候选**（GPT121 裁定：r2 预算断采 → 新 run `g3-r3-20270101`；§3.8 三段授权）；代理部署与 V0–V8 验证写入授权文本、三段授权、**预算监控在 Gate 0 第 1–2 步启动（Gate A 只核验同一实例仍运行、不得再启动第二个监控实例）**、**Gate A 结束停止 18080/18081/18082**（不保留后台代理等 Gate B）、V1/V2 allowlist 收窄 `cdn.alpinelinux.org`、V8 必测（主日志写失败 → `.faillog` + stderr 告警）、V1 依 GPT120 勘误采用同口径替代判据。
> **前置**：**Gate 0（r3 新 run 预算监控建立 + 旧现场状态复核与环境归一化）已完成并经 GPT 核验通过**。三段：Gate 0 → **本文件（Gate A）** → Gate B。

## 一、授权对象与范围
- **授权对象**：ZCode 主会话（在专用发行版 `bench-pilot-disposable` 内执行）；GPT（核验）。
- **授权事项（仅 Gate A，按顺序）**：
  1. **只核验 Gate 0 ② 已启动的新 run 预算监控仍在运行**（进程存活 + `budget_state.json` 新鲜度 ≤10s；**不得再启动第二个监控实例**）；
  2. 在 WSL 部署/核验 G3 专用代理副本 v1.1.3 到 `/root/g3/g3_allowlist_proxy.py`（**10,499 B** / sha256 `de4e6357b9156508c425c01f9cb585f5975de6fd69fea5787690ab462b5481ae`；**若该文件已存在（r2 Gate A 部署）→ 核验 SHA 相符后复用；不符 → `BLOCKED_ENV`**；核对原 `/root/g2/g1c_allowlist_proxy.py`、`/root/g1/g1c_allowlist_proxy.py` SHA 未变、不启动）；
  3. 按《G3-专用代理副本-规格与验证计划-v1.2-20270101.md》执行 **V0 → V1 → V2a → V2b → V2c → V3 → V4 → V5 → V6 → V8**（V7 收尾见第 4 项，仅执行一次）：V0（部署/哈希/`--idle-timeout` 参数校验）→ V1（>60s 单向 HTTPS 下载，allowlist 仅 `cdn.alpinelinux.org`，主实例 18080 默认 600s；**依 GPT120 V1 勘误：`curl_rc==0`、`size_download==Content-Length`、`time_total>60`、`new_connects==1`、`normal_eof` 且 `duration_s` 与 `time_total` 相符；代理接收字节计数仅佐证**）→ V2a（18081 空闲关闭 + `idle_timeout_close`）→ V2b（18082 单向活跃 >idle 不被切）→ V2c（18082 复用：RST → `relay_error`）→ V3（allowlist 回归）→ V4（日志格式）→ V5（监听/无直连旁路 + 基础网络隔离检查 §2.2 ①）→ V6（diff 范围）→ **V8 必测（GPT113 修正流程：正常启动 → CONNECT 并确认 HTTP/1.1 200 且主日志已写 `decision=allowed`（源码顺序 `_send(200)`→`_log(allowed)`→`_relay(up)`）→ 此后才注入（主日志路径换目录 mv+.mkdir，root 仍必失败；目录可写以验 `.faillog`）→ 正常关闭触发 `normal_eof`（双向 EOF、无 idle 关闭、无 relay_error；最大等待 15s）→ 断言 `.faillog` 出现 `log_write_failed`（orig_event=normal_eof）+ stderr `G3_PROXY_LOG_FAIL`；15s 超时或 orig_event≠normal_eof → 如实判 FAIL）**；
  4. **V7 收尾（GPT109 P0-3）**：**停止 18080 主代理与 18081/18082 临时实例；`ss -lntup` 确认 18080/18081/18082 全部无监听**；不保留后台代理等 Gate B（Gate B 按 §4.1 各阶段重新启动）；
  5. 证据封存至新 EV `ic27-tmp/g3-r3-20270101/00-precheck/proxy-v11/`（**V0–V8 全部输出（含 `V8-logfail-fallback.txt`、`V8-faillog`、`V8-stderr.txt`）** + sha256sum + MANIFEST），写 `gateA-summary.md`，交 GPT 核验。
- **run-id**：`g3-r3-20270101`；证据目录 `ic27-tmp/g3-r3-20270101/`（新目录；旧 run `ic27-tmp/g3-20261231/`、`ic27-tmp/g3-r2-20261231/` 只读不动）。

## 二、明确禁止（Gate A 不含）
- 不启动 / 停止 Docker Engine、不拉取/构建镜像、不创建容器、不运行 Agent/模型、不执行任何 S00–S13 步骤、不重试 S06、不进入 S07。
- 不改冻结代理（`/root/g2/…`、`/root/g1/…`）、不改 v1.0.5/v1.1/v1.1.1/v1.1.2/v1.1.3/v1.1.4/v1.1.5/v1.1.6/v1.1.7/v1.1.8/v1.2 文档与旧 run 证据、不扩大 allowlist（测试实例仅 `--allow cdn.alpinelinux.org` 单主机）、不改隔离规则。
- 不碰每日 `Ubuntu-24.04` / Docker Desktop / `EnableDockerAI`；不注销/销毁 `bench-pilot-disposable`；不 commit/push（除经确认的 GitHub 交付包）。

## 三、停止条件
- 六项隔离复验任一不符 / 部署 SHA 不符 / V0–V8 任一 FAIL → `BLOCKED_ENV` 停，保留证据，不调参绕过。
- 预算监控失效/断采 → `BUDGET_MONITOR_FAILED` / 记 `BUDGET_MONITOR_GAP` 停。

## 四、授权确认
- 用户决定：________________（待用户明确回复：**「确认授权 Gate A 代理预检」**）
- 确认日期：__________
- 备注：Gate A 完成并 GPT 核验通过后，须另行 Gate B 授权才可开始 S00–S13（代理在 Gate B 内按阶段重新启动）。

---
*ZCode 主会话，2027-01-01；G3 新 run `g3-r3-20270101` Gate A 代理预检授权文本草案 v1.2（依据 v1.2 FINAL 候选 `265c5853…f2df21`；待 GPT 签发 FINAL ACCEPTED + Gate 0 核验 + 用户明确批准）。*
