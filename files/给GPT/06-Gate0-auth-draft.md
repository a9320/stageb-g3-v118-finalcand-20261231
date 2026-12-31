# G3 新 run `g3-r2-20261231` · **Gate 0 · 旧现场收尾与环境归一化授权文本（草案 v1.1.8）** · 2026-12-31

> 状态：**草案（未授权；待 v1.1.8 FINAL 冻结后回填绑定 SHA，再由用户明确批准）**。
> 依据：G3 任务书 **v1.1.8 草案**（按 GPT建议107/108/109/110/111/112/113/114/115 修订；§3.8 三段授权）；**GPT建议109/110/111**：先不要进入 Gate A；keepalive 先识别（不杀；可能自动重启 Docker → 暂停交用户/GPT）；drop-in 删除前核路径/SHA/内容/来源（不符即停不删）；**新 run 预算监控启动提前到 Gate 0 第 1–2 步（GPT111 P0-1，闭合 S-4：先创建并核验新 EV 预算目录 → 启动新 run Windows 预算监控 → 首样本 `ts` 新鲜 ≤10s → 才执行任何 Gate 0 WSL 操作）**；Gate A 只核验同一监控实例仍运行、不得再启动第二个监控实例；Gate B 沿用同一实例至 S12；Gate 0 完成后先交 GPT 核验再进 Gate A。
> 三段授权顺序：**本文件 = Gate 0** → Gate A（代理预检）→ Gate B（完整 G3）。
> （引用记录，不部署：G3 专用代理 v1.1.3，10,499 B，sha256 `de4e6357b9156508c425c01f9cb585f5975de6fd69fea5787690ab462b5481ae`——部署属 Gate A。）

## 一、授权对象与范围
- **授权对象**：ZCode 主会话（在专用发行版 `bench-pilot-disposable` 内执行 + Windows 侧预算监控启动）；GPT（核验）。
- **授权事项（仅 Gate 0，严格按序；不启动任何 Docker/代理/测试）**：
  1. **① 创建并核验新 EV 的预算目录**：新建 `ic27-tmp/g3-r2-20261231/08-budget/`（空目录；核验无旧样本/无残留预算文件）。
  2. **② 启动新 run Windows 预算监控**（任务书 §2.9 命令，新 EV 路径；记录 PID/启动时间/命令行）：确认首样本 `ts` 新鲜 ≤10s；此后持续运行（Gate A 只核验、不再启动新实例；Gate B 沿用至 S12）。
  3. **③ 先识别 keepalive（必须在停止 Docker Engine 之前）**：查明身份、用途与自动重启行为（pid、cmdline、starttime、父进程/来源、是否定时任务/服务/看门狗、是否会拉起或重启 docker/containerd），全部记录入证据；**若它可能自动重启 Docker Engine → 必须暂停并交用户/GPT 决定，不得自行终止或禁用**；**不直接杀**。
  4. **④ 旧 run 预算监控收尾（GPT114/115 P0：停止前必须核验进程身份——PID 复用保护）**：停止前逐项核对 PID 3404 的身份并记录（**将 ExecutablePath、Name / ProcessName 与 PID、完整命令行、启动时间一起记录入证据**）：① 该 PID 存在；② **可执行文件路径（ExecutablePath）与进程名（Name / ProcessName）** 读取并核对（应为运行 `g1e_budget_monitor.py` 的 python 进程；读取失败算无法确认）；③ 命令行（cmdline）为 `g1e_budget_monitor.py` 且 `--log`/`--state` 指向旧 EV `ic27-tmp/g3-20261231/08-budget/`（旧 EV `budget_state.json` 记录 `pid=3404`、`proc_start_utc_filetime=134431863096241814`）；④ 该进程启动时间与旧 run 记录一致（`Get-Process`/`StartTime` 或等价 `proc_start_utc_filetime` 比对）；**上述任一字段无法读取，或任一不符/无法确认（含 PID 不存在、已被复用）→ 停（`BLOCKED_ENV`），不得停止该 PID**，如实记录并交用户/GPT；核验全部通过后才停止该进程（记录停止时间、最后样本、进程退出状态）；旧 EV `ic27-tmp/g3-20261231/08-budget/` 原样封存只读。
  5. **⑤ 旧 run Docker Engine 有序停止 + 恢复 masked**（等价旧 run S12 Engine-stop 清理）：记录 stop 前 `systemctl show docker.service -p Environment` → `systemctl stop docker.socket docker.service containerd.service` → `is-active` 均 inactive → `systemctl mask docker.service docker.socket containerd.service` → `is-enabled` 均 masked → **G3 drop-in 安全删除**（核对通过才删）：
     - 精确路径 `/etc/systemd/system/docker.service.d/10-g3-proxy.conf`；
     - 文件存在且为普通文件、sha256 == `95660f16e1d49cf1be685c87198b9f61865d12694ac04c4fbf0d9c00583f9da7`（150 B）；
     - 内容 == 4 行预期（`[Service]` + `Environment="HTTP_PROXY=http://127.0.0.1:18080"` + `Environment="HTTPS_PROXY=http://127.0.0.1:18080"` + `Environment="NO_PROXY=localhost,127.0.0.1"`）；
     - 来源 == 旧 run S00 写入记录（`ic27-tmp/g3-20261231/00-precheck/docker-proxy-dropin.txt`，PRE_EXISTING=no）；
     - **任一不符或无法确认 → 停（`BLOCKED_ENV`），不得删除**；
     匹配后删除该文件 → `systemctl daemon-reload` → 记录删除后状态 + 与 G1 基线对比 → `ps -eo pid,comm,args | grep -Ei 'dockerd|containerd' | grep -v grep || echo none` → `docker info` 失败记录。
  6. **⑥ 新 run 环境归一化**：确认旧 run 代理已停（**代理停止态检查**：18080/18081/18082 无监听）、`/root/g3-r2/` 尚不存在、新 EV `ic27-tmp/g3-r2-20261231/` 已建；**基础网络隔离检查**（§2.2 ①：rule 100 / main 无默认路由 / table 100 / IPv6 / rp_filter；发行版启动后 apply + verify）；**Gate 0 不做代理运行态检查（不要求 18080 正在监听）**。
  7. **⑦ 证据交 GPT 核验**：证据输出 `ic27-tmp/g3-r2-20261231/00-precheck/gate0-env-normalize/`（命令/输出/时间/退出码 + ①② 预算目录核验/监控启动/首样本新鲜度记录），写 `gate0-summary.md`；**完成后先交 GPT 核验**，通过后才可进入 Gate A。
- **run-id**：`g3-r2-20261231`；证据目录 `ic27-tmp/g3-r2-20261231/`（新目录）。旧 run `ic27-tmp/g3-20261231/` 只读不动。

## 二、明确禁止（Gate 0 不含）
- **不启动 Docker Engine**、不拉取/构建镜像、不创建容器、不运行 Agent/模型、不部署代理副本、不启动任何代理、不运行 V0–V8 验证、不执行 S00–S13、不重试 S06、不进入 S07。
- 不改冻结代理（`/root/g2/…`、`/root/g1/…`）、不改 v1.0.5/v1.1/v1.1.1/v1.1.2/v1.1.3/v1.1.4/v1.1.5/v1.1.6/v1.1.7/v1.1.8 文档、不改旧 run 证据、不扩大 allowlist、不改隔离规则。
- 不碰每日 `Ubuntu-24.04` / Docker Desktop / `EnableDockerAI`；不注销/销毁 `bench-pilot-disposable`；不 commit/push（除经确认的 GitHub 交付包）。

## 三、停止条件
- 任一步失败/输出不符 / keepalive 可能自动重启 Docker / drop-in 核对不符 → 停并保留证据（`BLOCKED_ENV` 口径），不绕过、不删除。

## 四、授权确认
- 用户决定：________________（待用户明确回复：**「确认授权 Gate 0：旧现场收尾与环境归一化」**）
- 确认日期：__________
- 备注：Gate 0 完成后须先交 GPT 核验，再另行 Gate A 授权（代理预检）与 Gate B 授权（完整 G3）。

---
*ZCode 主会话，2026-12-31；G3 新 run `g3-r2-20261231` Gate 0 授权文本草案 v1.1.8（依据 v1.1.8 草案；待冻结回填 SHA 与用户批准）。*
