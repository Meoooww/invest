# invest — 基于 vn.py (VeighNa) 的自动交易系统

统一接入富途（港美股）、长桥（港美股/A股）、币安（加密），策略与券商解耦，当前阶段只跑**模拟盘**。

## 1. 克隆父仓库，按需加载代码

父仓库维护[交易笔记](note.md)、[一期技术需求与开发计划](TRD-一期.md)及其[架构图](vnpy-architecture.svg)。只看或修改文档时，普通克隆即可。

```bash
git clone https://github.com/Meoooww/invest.git
cd invest
```

三个代码仓库以 Git 子模块管理。父仓库记录每个子模块的提交版本，普通克隆后，子模块目录为空。在父仓库根目录按需要执行以下命令。

| 需要的代码 | 加载命令 |
| --- | --- |
| 量化交易应用与策略 | `git submodule update --init -- quant-trader` |
| vn.py 框架源码 | `git submodule update --init -- vnpy` |
| 富途网关 fork | `git submodule update --init -- vnpy_futu` |

也可以在同一条命令末尾列出多个目录。需要全部三个仓库时运行：

```bash
git submodule update --init --recursive
```

以后拉取父仓库的新提交后，对需要的子模块再次执行表中的命令，即可同步到父仓库记录的版本。

`book/` 和 `book_summary/` 是本地资料目录，Git 会忽略它们。已有工作区中的 `vnpy_binance/` 和 `vnpy_longbridge/` 是另行准备的参考仓库。

## 2. 环境搭建（macOS）

### 2.1 前提

- macOS，Homebrew 已安装
- 本机 Python 3.14 对 vnpy/futu-api 太新，**必须用 Python 3.12**
- 运行富途脚本时需启动并登录 **Futu OpenD**（[下载](https://openapi.futunn.com/futu-api-doc/)），API 端口 `11111`
- 网络固定使用：vpn-香港-规则

### 2.2 一次性搭建

在父仓库根目录执行。下文的富途示例需要三个子模块。

```bash
git submodule update --init -- quant-trader vnpy vnpy_futu
brew install python@3.12
/opt/homebrew/bin/python3.12 -m venv .venv
.venv/bin/python -m pip install -i https://pypi.tuna.tsinghua.edu.cn/simple \
  -e ./vnpy -e ./vnpy_futu vnpy_ctastrategy importlib_metadata
```

### 2.3 验证导入

**不要在 `invest/` 目录下执行 `python -c "import vnpy_futu"`**，`invest/vnpy_futu/` 子目录会遮住已安装的包。在 `quant-trader/` 下运行：

```bash
cd quant-trader
../.venv/bin/python -c "import vnpy, futu; from vnpy_futu import FutuGateway; print('OK', vnpy.__version__)"
```

### 2.4 PyCharm 运行配置

- 解释器：`invest/.venv/bin/python`
- Working directory：`quant-trader/`
- 环境变量：在 Run Configuration 里填（见第 3.4 节）



## 3. 富途模拟盘快速开始

以下富途脚本在 `quant-trader/` 目录下执行，默认**模拟盘**，凭证只从环境变量读取。

### 3.1 前置：检查 OpenD 端口

```bash
nc -z 127.0.0.1 11111 && echo OpenD OK
```

OpenD 没开时不要跑脚本：SDK 连不上会一直重试，不会退出。

### 3.2 富途连通性自检（连接、合约、账户、行情）

```bash
../.venv/bin/python scripts/futu_check.py                  # 美股（默认）
FUTU_MARKET=HK ../.venv/bin/python scripts/futu_check.py   # 港股
```

最后输出 `>>> 连接/查询链路： 打通` 即通过。

### 3.3 富途下单/撤单测试（港股模拟盘）

```bash
../.venv/bin/python scripts/futu_order_test.py
```

下远低于市价的限价买单（默认 00700 @ 100 HKD，100 股），不会成交；下单后立即撤单。状态依次为 `提交中 → 未成交 → 已撤销`，输出 `打通（已成功撤单）` 即通过。

### 3.4 环境变量参考

| 变量 | 默认值 | 说明 |
|---|---|---|
| `FUTU_HOST` | `127.0.0.1` | OpenD 地址 |
| `FUTU_PORT` | `11111` | OpenD 端口 |
| `FUTU_MARKET` | `US` | `US` / `HK` / `HK_FUTURE`（仅 futu_check） |
| `FUTU_ENV` | `SIMULATE` | 显式设 `REAL` 才会连实盘 |
| `FUTU_SYMBOL` | 按市场自动 | 订阅标的（仅 futu_check） |
| `FUTU_HOLD_SEC` | `15` | 连接后保持运行秒数（仅 futu_check） |
| `FUTU_PASSWORD` | 空 | 交易解锁密码，模拟盘不需要 |
| `FUTU_TEST_SYMBOL` | `00700` | 下单标的（仅 futu_order_test） |
| `FUTU_TEST_PRICE` | `100.0` | 限价（仅 futu_order_test） |
| `FUTU_TEST_VOLUME` | `100` | 数量（仅 futu_order_test） |

## 4. 安全约定

- 凭证（App Key、Token、交易密码、私钥）**不写进代码、不提交 git**，统一用环境变量
- `vt_setting.json`、`.env` 已被 `.gitignore` 排除
- 默认环境一律设为模拟；显式 `REAL` 才会连实盘
