# Hermes Agent v0.22.4 RISC-V 部署指南

> **目标**：在 em20-dk (riscv64) 板子上部署 Hermes Agent  
> **验证**：2026-11-02 · em20-dk · GitHub `liyunxi1992/hermes-tps` commit `dfc6f98b`（8G 内存机型）  
> **验证**：2026-11-26 · em20-dk · **2G 内存机型** · commit `aa9c6b79`（DT 内存节点限制，见「[2G 内存机型适配](#2g-内存机型适配2026-11-26-实测)」）  
> **状态**：✅ 部署成功，Gateway 稳定运行（8G / 2G 两种机型均验证通过）

## 快速导航

| 步骤 | 说明 | 耗时 |
|------|------|------|
| [Step 0](#step-0--网络前置必做) | eth3 降速（必做） | 1 分钟 |
| [Step 0.5](#step-05--rootfs-扩容必做出厂仅-3g) | rootfs 扩容（必做，出厂仅 3G） | 3 分钟 |
| [Step 1](#step-1--基础环境) | 系统依赖安装 | 5 分钟 |
| [Step 2](#step-2--rust-工具链) | Rust 1.99.1 | 5 分钟 |
| [Step 3](#step-3--libheif-编译) | libheif 源码编译 | 15 分钟 |
| [Step 4](#step-4--uv--python) | uv + Python 3.14 | 3 分钟 |
| [Step 5](#step-5--拉取代码) | 克隆代码 | 2 分钟 |
| [Step 6](#step-6--安装依赖) | Python 依赖安装 | 45 分钟 |
| [Step 7](#step-7--配置模型) | 配置模型与凭证 | 3 分钟 |
| [Step 8](#step-8--启动验证) | 启动与验证 | 2 分钟 |

---

## 环境要求

- **硬件**：em20-dk (riscv64)，8 核 / 9.6GB 内存 / 58GB 磁盘（8G 机型）
  - 2G 内存机型已实测可用，见「[2G 内存机型适配](#2g-内存机型适配2026-11-26-实测)」
- **系统**：Ubuntu 24.04 LTS
- **磁盘空间**：部署后约需 5-6 GB（**出厂 rootfs 仅 3G，必须先扩容**，见 Step 0.5）

---

## Step 0 — 网络前置（必做）

**问题**：板子千兆网口存在物理层错误，导致 HTTPS 超时（HTTP 正常）

**解决**：降速到 100Mbps

```bash
sudo ethtool -s eth3 speed 100 duplex full autoneg on
```

**验证**：

```bash
curl -sS -o /dev/null -w "%{http_code}\n" -m 15 https://github.com
# 应返回 200
```

**固化配置**（可选，防止重启失效）：

```bash
sudo tee /etc/systemd/system/eth3-speed.service > /dev/null << 'EOF'
[Unit]
Description=Set eth3 to 100Mbps
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/ethtool -s eth3 speed 100 duplex full autoneg on
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable eth3-speed.service
```

---

## Step 0.5 — rootfs 扩容（必做，出厂仅 3G）

**问题**：出厂烧录的 SD 卡 rootfs 分区只有 **3G**（装完系统后仅剩 ~1.2G，不够装 Hermes），SD 卡上其余 **~59.6G 空间完全未分配**。

> 另有 eMMC `/dev/mmcblk0`（57.6G）整盘未挂载——那是另一颗芯片上的独立分区，**无法合并**进 SD 卡的 rootfs，本次不用它。

**在线扩容（无需重启，2026-11-26 实测通过）**：

```bash
# 1. 备份分区表（回滚用）
sfdisk -d /dev/mmcblk1 > /root/parttable.mmcblk1.bak

# 2. 将剩余空间全部扩给分区 2（rootfs）
echo ',+' | sfdisk --no-reread -N 2 /dev/mmcblk1

# 3. 更新分区（rootfs 在用会提示 "Device or resource busy"，属正常，
#    内核已通过 sysfs 更新分区大小，可继续下一步）
partx -u --nr 2 /dev/mmcblk1

# 4. 在线扩容 ext4 文件系统
resize2fs /dev/mmcblk1p2
```

**验证**：

```bash
df -h /
# 应显示：/dev/mmcblk1p2  58G  ...  49G  13% /
```

---

## Step 1 — 基础环境

安装系统依赖（一条命令）：

```bash
sudo apt update
sudo apt install -y git curl build-essential python3-venv python3-dev \
  cmake pkg-config libde265-dev libx265-dev libaom-dev \
  libjpeg-dev libpng-dev zlib1g-dev ripgrep
```

⚠️ **不要安装 `libheif-dev`**（Ubuntu 仓库版本太旧，会干扰 Step 3）

> `ripgrep` 用于 file search 工具：riscv64 无预编译 rg，走 PATH fallback（代码要求 rg ≥ 14，Ubuntu 24.04 apt 提供 14.1.0）

---

## Step 2 — Rust 工具链

**为什么需要**：3 个依赖需要从源码编译 Rust 扩展（`firecrawl-anydoc`、`cryptography`、`resvg-py`）

**安装 Rust 1.99.1**：

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain 1.99.1
```

**关键：设置 PATH**（必须优先使用 rustup 的 cargo）：

```bash
export PATH="$HOME/.cargo/bin:$PATH"
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
```

**验证**：

```bash
cargo --version
# 必须输出：cargo 1.99.1 ...
```

---

## Step 3 — libheif 编译

**为什么需要**：`pillow-heif==1.6.0` 强制要求 libheif ≥ 1.23.1，Ubuntu 仓库只有 1.17.6

**下载源码**：

```bash
cd /tmp
curl -sSL -o libheif-1.23.1.tar.gz \
  https://github.com/strukturag/libheif/releases/download/v1.23.1/libheif-1.23.1.tar.gz
```

> 如果下载超时，可在办公电脑下载后 scp 到板子

**编译安装**（8 核约 15 分钟）：

```bash
cd /tmp
tar xzf libheif-1.23.1.tar.gz
cd libheif-1.23.1
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON \
         -DBUILD_TESTING=OFF -DWITH_EXAMPLES=OFF
make -j8
sudo make install
sudo ldconfig
```

**验证**：

```bash
pkg-config --modversion libheif
# 必须输出：1.23.1
```

---

## Step 4 — uv & Python

**安装 uv 0.13.4**：

```bash
curl -LsSf https://astral.sh/uv/0.13.4/install.sh | sh
source ~/.local/bin/env
uv --version
```

**安装 Python 3.14**：

```bash
uv python install 3.14
```

---

## Step 5 — 拉取代码

**HTTPS 方式**（推荐，仓库公开，无需配置凭证）：

```bash
cd ~
git clone --depth 1 https://github.com/liyunxi1992/hermes-tps.git Hermes-agent-v0.22.40test
cd Hermes-agent-v0.22.40test
```

**SSH 方式**（需先配置下方的 SSH key）：

```bash
git clone --depth 1 git@github.com:liyunxi1992/hermes-tps.git Hermes-agent-v0.22.40test
```

**SSH key 配置**（仅 SSH 方式需要）：

```bash
ssh-keygen -t ed25519 -C "your.name@intchains.cn"
cat ~/.ssh/id_ed25519.pub
# 复制公钥到 GitHub → Settings → SSH and GPG keys → New SSH key
```

**验证**：

```bash
git log --oneline -1
# dfc6f98b docs: Add RISC-V riscv64 deployment guide
```

---

## Step 6 — 安装依赖

⚠️ **建议在 tmux 中执行**（防止 SSH 断线中断安装）：

```bash
sudo apt install -y tmux
tmux new -s install
```

**创建虚拟环境**：

```bash
cd ~/Hermes-agent-v0.22.40test
source ~/.local/bin/env
uv venv --python 3.14 .venv
```

**安装核心依赖**（约 30-45 分钟，其中 `firecrawl-anydoc` 约 27 分钟）：

```bash
uv pip install -e . "pillow-heif==1.6.0"
```

**安装消息平台依赖**（约 5 分钟）：

```bash
uv pip install -e ".[messaging,telegram]" "pillow-heif==1.6.0"
```

**安装飞书依赖**（约 4 分钟）：

```bash
uv pip install "lark-oapi==1.6.8" "qrcode==7.4.2"
```

**验证安装**：

```bash
.venv/bin/hermes --version
# Hermes Agent vgit.dfc6f98 (2026.9.24)
```

---

## Step 7 — 配置模型

**配置模型端点**：

```bash
cd ~/Hermes-agent-v0.22.40test
source ~/.local/bin/env

.venv/bin/hermes config set model.provider custom
.venv/bin/hermes config set model.base_url "http://llm.intchains.in:9000/v1"
.venv/bin/hermes config set model.api_key "<你的 API key>"
.venv/bin/hermes config set model.default "deepseek-v4-pro"
```

**配置飞书**（可选）：

```bash
.venv/bin/hermes config set FEISHU_APP_ID "cli_xxxxxxxx"
.venv/bin/hermes config set FEISHU_APP_SECRET "xxxxxxxx"
.venv/bin/hermes config set FEISHU_DOMAIN feishu
.venv/bin/hermes config set FEISHU_CONNECTION_MODE websocket
```

**配置 Telegram**（可选）：

```bash
.venv/bin/hermes config set TELEGRAM_BOT_TOKEN "123456:ABC-xxx"
```

> Telegram 需要代理，见文档末尾的「Telegram 代理配置」

**验证配置**：

```bash
.venv/bin/hermes config get model
```

---

## Step 8 — 启动验证

**启动 Gateway**：

```bash
cd ~/Hermes-agent-v0.22.40test
source ~/.local/bin/env
nohup .venv/bin/hermes gateway run > /tmp/gateway.log 2>&1 &
```

**验证运行状态**：

```bash
.venv/bin/hermes status
# 应显示：Gateway: ✓ running
```

**测试模型调用**：

```bash
.venv/bin/hermes -z "1+1等于几？只回答数字"
# 应返回：2
```

**测试文件工具**：

```bash
.venv/bin/hermes -z "读取 /etc/hostname 并只回答内容"
# 应返回：em20-dk
```

**测试 terminal 工具**（需先按「[已知限制与工具适配](#已知限制与工具适配)」打双 patch）：

```bash
.venv/bin/hermes -z "用 terminal 工具执行命令: uname -m 并只回答输出"
# 应返回：riscv64
```

---

## 2G 内存机型适配（2026-11-26 实测）

出厂 9.6G 板子被**设备树 memory 节点**限制到 2G（DT reg 只映射 2 个 bank，`MemTotal: 1.9G`），是硬件级硬限制（非 cgroup、非内核参数），软件层无法解除——正好模拟低内存机型。**在该配置下全流程实测通过**。

### 核心结论：2G 内存不影响可部署性

实测编译期内存水位：全程 `MemAvailable > 1.75G`，swap 几乎未用，零 OOM。内存不是瓶颈，编译速度的瓶颈在 **CPU（8 核 1.58GHz 同频）+ 内存带宽**。

### 必做：创建 swap 兜底

出厂无 swap，极端编译尖峰有 OOM 风险，建 4G swap 文件（磁盘扩容后空间充足）：

```bash
dd if=/dev/zero of=/swapfile bs=1M count=4096 status=none
chmod 600 /swapfile
mkswap /swapfile > /dev/null
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab   # 持久化
```

### 编译并行度实测数据

| 测试 | -j2 | -j4 | -j8 |
|------|-----|-----|-----|
| Rust 全量编译（regex+zstd-sys） | 184s | **136s** | 214s |
| libheif 全量编译（C++） | — | 861s | **728s** |
| 内存峰值后剩余 | >1.75G | >1.75G | >1.75G |

- **C/C++（make）**：编译单元小、进程多，**`-j8` 不用限制**，比 -j4 快 15%
- **Rust（cargo）**：rustc 单进程内存占用大，-j8 时内存带宽争用反而**更慢**（比 -j4 慢 57%）。**推荐 `CARGO_BUILD_JOBS=4`**：
  ```bash
  export CARGO_BUILD_JOBS=4   # pip 编译 Rust 扩展（firecrawl-anydoc 等）时生效
  ```
  或编译单个包时 `cargo build -j4`

### 2G 机型编译耗时参考（8G 机型指南值的对照）

- libheif（Step 3）：-j8 约 12 分钟（8G 机型约 15 分钟，相当）
- Rust 扩展大头 `firecrawl-anydoc`：**实测核心依赖全量约 38 分钟**（8G 机型约 30-45 分钟，相当；期间 swap 峰值 ~400M，无 OOM）
- `cryptography` / `resvg-py`：与 firecrawl-anydoc 并行编译完成，未额外增加总时长

### 2G 机型部署实测结果（2026-11-26 · commit aa9c6b79）

| 项目 | 结果 |
|------|------|
| Step 0-8 全流程 | ✅ 通过 |
| Gateway 运行内存 | ~265MB RSS（CPU 44%，Mem 13.8%） |
| 空闲时 MemAvailable | 1.5G（总 1.9G） |
| 模型调用（`-z "1+1"`） | ✅ 返回 2 |
| 文件工具（读 /etc/hostname） | ✅ 返回 taco-dk |
| terminal 工具（`uname -m`） | ✅ 返回 riscv64（1.00s，双 patch 后） |
| 双 patch | ✅ 必须打（本机型同样报 `unsupported architecture: riscv64`） |

**结论：2G 内存机型完全可部署运行 Hermes Agent**，编译期靠 4G swap 兜底，运行期 Gateway 仅占 265MB。

---

## 常见问题排查

| 症状 | 原因 | 解决方法 |
|------|------|----------|
| `git clone` / `curl https` 超时 | eth3 网络问题 | 执行 Step 0 降速命令 |
| 磁盘空间不足（rootfs 仅 3G） | 出厂分区未扩 | 执行 Step 0.5 扩容 |
| `error: feature 'edition2024' is required` | 使用了系统 cargo 1.75 | `export PATH="$HOME/.cargo/bin:$PATH"` |
| 编译中途被杀（无报错退出） | 2G 机型内存尖峰 OOM | 确认 swap 已启用（`free -h`），设 `CARGO_BUILD_JOBS=4` |
| `fatal error: libheif/heif_tiling.h: No such file` | 缺少 libheif 1.23.1 | 执行 Step 3 编译安装 |
| `unsupported architecture: riscv64` | terminal 工具的 pm 模块不识别 riscv64 | 打双 patch（见「已知限制与工具适配」），升级后需重打 |
| `No adapter available for feishu` | 缺少飞书依赖 | 安装 `lark-oapi` 和 `qrcode` |
| `telegram connect timed out` | Telegram 需要代理 | 配置代理（见下文） |
| `command not found: uv` | 环境未激活 | `source ~/.local/bin/env` |
| `command not found: hermes` | 使用 venv 中的 | `.venv/bin/hermes` |

**日志位置**：

```bash
~/.hermes/logs/agent.log      # 主日志
~/.hermes/logs/errors.log     # 错误日志
/tmp/gateway.log              # Gateway 输出
```

**查看最近错误**：

```bash
tail -50 ~/.hermes/logs/agent.log | grep -i error
```

---

## 已知限制与工具适配

### terminal 工具 riscv64 修复（已解决 ✅）

Agent 执行 shell 命令原报 `RuntimeError: unsupported architecture: riscv64`。
**根因有两层**，单 patch `pm/store.py` 无效（实测验证）：

```
terminal 工具
  └─ pm.installed_package() / pm.env_for()
       └─ pm/store.py :: current_target()
            └─ _native_machine()
                 └─ hermes_platform/host/facts.py :: normalize_arch()
                      └─ _ARCH_NAMES 归一化表
                          ← 卡点 1：无 riscv64 条目，返回 "unknown"
            ← 卡点 2：current_target() 的 elif 只认 arm64 / x64，"unknown" 直接抛异常
```

**修复 = 双 patch（板上已验证通过）**。先备份，进入代码目录后修改两个文件：

```bash
cd ~/Hermes-agent-v0.22.40test
cp pm/store.py pm/store.py.bak
cp hermes_platform/host/facts.py hermes_platform/host/facts.py.bak
```

**Patch 1：`hermes_platform/host/facts.py`**（`_ARCH_NAMES` 表加 2 项）：

```python
_ARCH_NAMES = {
    "amd64": "amd64", "x86_64": "amd64", "x64": "amd64",
    "arm64": "arm64", "aarch64": "arm64",
    "x86": "x86", "i386": "x86", "i686": "x86",
    "riscv64": "riscv64", "riscv64gc": "riscv64gc",   # ← 新增
}
```

**Patch 2：`pm/store.py`**（`current_target()` 加 1 分支）：

```python
def current_target() -> str:
    machine = _native_machine()
    if machine in ("arm64", "aarch64"):
        arch = "arm64"
    elif machine in ("x86_64", "amd64", "x64"):
        arch = "x64"
    elif machine in ("riscv64", "riscv64gc"):          # ← 新增
        arch = "riscv64"                                # ← 新增
    else:
        raise RuntimeError(f"unsupported architecture: {platform.machine()}")
    ...
```

板上验证结果：

```text
$ python -c "from pm.store import current_target; print(current_target())"
linux-riscv64

$ hermes -z "用 terminal 工具执行命令: uname -m 并告诉我输出"
riscv64
agent.log: tool terminal completed (0.83s, 52 chars)
```

- terminal 走系统 `/usr/bin/bash` 兜底，执行成功（lock 无 `linux-riscv64` 条目时
  `installed_package()` 返回 None，不抛异常）
- 回滚：`cp pm/store.py.bak pm/store.py && cp hermes_platform/host/facts.py.bak hermes_platform/host/facts.py` 后重启 gateway
- ⚠️ **升级 / 重新拉取代码后 patch 会被覆盖，需重打**（或推动上游 PR）

### 各工具 riscv64 支持现状

| 工具 | 恢复方式 | 状态 |
|------|---------|------|
| terminal / shell | 上面的双 patch | ✅ 已验证可用 |
| file search | `sudo apt install ripgrep`（走 PATH fallback，无需改 lock.json；代码要求 rg ≥ 14，Ubuntu 24.04 apt 提供 14.1.0） | ✅ 已验证可用 |
| 文件读写 / 网页抓取 | 无需适配 | ✅ 可用 |
| transcription（语音转写） | **板子本地不支持**（whispercpp 无 riscv64 构建、无 PATH fallback）；**只支持 API 转写**：在 config.yaml 的 stt 段切云 provider（groq / openai / mistral / xai / elevenlabs / deepinfra）并配 key | ❌ 本地暂不支持，仅 API |
| browser | 分层：CLI 是 npm `any` 包可装（PATH fallback，需 node）；**cloud 模式最可能通**（Chromium 跑远端 provider）；local 模式卡 riscv64 Chromium（Playwright CDN 无构建，可试 `AGENT_BROWSER_EXECUTABLE_PATH` 指系统 chromium） | ⚠️ 待实测（优先 cloud 模式） |
| Computer Use（cua-driver） | 上游无 riscv64 二进制；理论路径 = 源码编译 cua-driver-rs（Rust）+ `CUA_DRIVER_CMD` override + X 桌面环境 | ❌ 暂不支持（工程量大，无桌面则无意义） |

browser cloud 模式待实测（最可能通）；Computer Use / 本地 whisper 需上游支持或大工程量自编译，本地暂无可用路径。

---

## 附录：Telegram 代理配置

Telegram 在国内需要代理访问。

**在办公电脑上启动中继**（假设本机代理监听 127.0.0.1:7890）：

```python
# proxy_relay.py
import socket, threading

LISTEN = ('0.0.0.0', 10808)
UPSTREAM = ('127.0.0.1', 7890)   # 改成你的代理端口

def transfer(src, dst):
    try:
        while True:
            data = src.recv(8192)
            if not data: break
            dst.sendall(data)
    except: pass

def handle(c):
    u = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    u.connect(UPSTREAM)
    t1 = threading.Thread(target=transfer, args=(c, u), daemon=True)
    t2 = threading.Thread(target=transfer, args=(u, c), daemon=True)
    t1.start(); t2.start(); t1.join(); t2.join()

srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(LISTEN); srv.listen(50)
print(f"relay {LISTEN} -> {UPSTREAM}")
while True:
    client, _ = srv.accept()
    threading.Thread(target=handle, args=(client,), daemon=True).start()
```

运行：

```bash
python3 proxy_relay.py
```

**在板子上配置代理**：

```bash
echo 'TELEGRAM_PROXY=http://<办公电脑IP>:10808' >> ~/.hermes/.env
.venv/bin/hermes gateway restart
```

---

## 环境速查

**关键版本**：
- Rust: 1.99.1
- Python: 3.14.8
- uv: 0.13.4
- libheif: 1.23.1

**关键路径**：
- 代码：`~/Hermes-agent-v0.22.40test`
- 配置：`~/.hermes/config.yaml`
- 凭证：`~/.hermes/.env`
- 日志：`~/.hermes/logs/`

**每次新终端激活环境**：

```bash
source ~/.local/bin/env
export PATH="$HOME/.cargo/bin:$PATH"
cd ~/Hermes-agent-v0.22.40test
```
