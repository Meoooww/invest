# invest — 基于 vn.py (VeighNa) 的自动交易系统

统一接入富途（港美股）、长桥（港美股/A股）、币安（加密），策略与券商解耦，当前阶段只跑**模拟盘**。

## 克隆父仓库，按需加载代码

父仓库维护[交易笔记](note.md)、[一期技术需求与开发计划](var/TRD-一期.md)及其[架构图](vnpy-architecture.svg)。只看或修改文档时，普通克隆即可。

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

## 环境搭建（macOS）

### 前提

- macOS，Homebrew 已安装
- 本机 Python 3.14 对 vnpy/futu-api 太新，**必须用 Python 3.12**
- 运行富途脚本时需启动并登录 **Futu OpenD**（[下载](https://openapi.futunn.com/futu-api-doc/)），API 端口 `11111`
- 网络固定使用：vpn-香港-规则

### 一次性搭建

在父仓库根目录执行。下文的富途示例需要三个子模块。

```bash
git submodule update --init -- quant-trader vnpy vnpy_futu
brew install python@3.12
/opt/homebrew/bin/python3.12 -m venv .venv
.venv/bin/python -m pip install -i https://pypi.tuna.tsinghua.edu.cn/simple \
  -e ./vnpy -e ./vnpy_futu vnpy_ctastrategy importlib_metadata
```

### 验证导入

**不要在 `invest/` 目录下执行 `python -c "import vnpy_futu"`**，`invest/vnpy_futu/` 子目录会遮住已安装的包。在 `quant-trader/` 下运行：

```bash
cd quant-trader
../.venv/bin/python -c "import vnpy, futu; from vnpy_futu import FutuGateway; print('OK', vnpy.__version__)"
```

### PyCharm 运行配置

- 解释器：`invest/.venv/bin/python`
- Working directory：`quant-trader/`
- 环境变量：在 Run Configuration 里填

### 持续盯盘

持续盯盘时请保持 macOS 桌面登录，同时调整壁纸设置，后续优化可
参考 [事故记录](quant-trader/docs/incidents/2026-12-09-桌面注销导致盯盘中断.md)

### 公众号文章下载

npm install -g @jackwener/opencli

