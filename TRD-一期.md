# 自动交易系统 TRD（技术需求与方案文档）

> 最后更新：2026-12-02
> 状态：富途美股模拟盘已完成 NVDA 买入、卖出及成交通知联调。设备提醒验收进度见 §3.2。

---

## 1. 背景与目标

### 1.1 背景
- 希望搭建一套"交易系统"：能**自动下单**，并且有一个**券商 API 接入层**，策略与具体券商解耦。
- 要求：基于 star 数较高的开源框架，**简单、可扩展**。
- 需要同时覆盖**券商（港美股为主）**和**加密货币**。

### 1.2 目标
1. 用开源框架搭起"策略 → 引擎 → 券商网关"的完整链路。
2. 先在**模拟盘**跑通：连接、行情订阅、账户/持仓查询、下单、撤单、委托/成交回报。
3. 将重要订单变化统一生成通知，交易者可以在手机或手表查看，并用同一事件编号核对本地记录。

### 1.3 非目标（当前阶段）
- 高频/低延迟交易。
- 实盘资金运行（模拟盘验证完成前不做）。

---

## 2. 框架选型

### 2.1 交易系统选型
**选用 vn.py 4.5.0**。理由：
- 券商中立：核心只定义统一的 `BaseGateway`，每个券商一个独立插件，策略代码不依赖具体券商，换券商只换插件和配置。
- 一个 `MainEngine` 可同时加载多个网关（如富途 + 币安）。
- 实现一个新券商只需继承 `BaseGateway`，实现 `connect / close / subscribe / send_order / cancel_order / query_account / query_position / query_history`，并通过 `on_tick / on_order / on_trade / on_position / on_account` 推送事件。



---

## 3. 技术架构

```
┌──────────────────────────────────────────────┐
│  策略层  vnpy_ctastrategy 等 App（CTA/算法单）   │
├──────────────────────────────────────────────┤
│  引擎层  MainEngine + EventEngine              │
│         （事件总线、委托管理、风控、数据记录）       │
├──────────────────────────────────────────────┤
│  网关层  BaseGateway 插件                        │
│   vnpy_futu │ vnpy_ib │ vnpy_longbridge │ vnpy_binance │
├──────────────────────────────────────────────┤
│  券商 SDK / 本地网关                              │
│   Futu OpenD │ IB Gateway │ longport SDK │ Binance REST/WS │
└──────────────────────────────────────────────┘
```

### 3.1 网关实现规范（vn.py 约定，所有自研/改造插件必须遵守）
- `send_order`：用 `req.create_order_data()` 生成 `OrderData`，状态置 `SUBMITTING`（失败置 `REJECTED`），**先 `on_order` 推送，再返回 `vt_orderid`**。
- 委托/成交优先走券商**推送**，轮询仅用于账户/持仓且要限频。
- 时间戳必须是**带时区**的 `datetime`，按标的所属市场时区处理。
- 不允许在插件导入时修改 vn.py 全局 UI 或全局状态。

### 3.2 消息推送统一接口

见 quant-trader/docs/TRD-261201-消息推送统一接口.md

---

## 4. 券商选型

### 4.1 用户现有账户
已有：富途、复星（星财富 App）、致富、腾达（GigaMoney）、贝塔、长桥
盈透开户中

### 4.2 各券商 API 与 vn.py 支持情况

| 券商 | 公开 API | vn.py 插件 | 插件最近更新 | 结论 |
|---|---|---|---|---|
| **富途** | 官方 Futu API，免费；需本地 OpenD 网关 | 官方 `vnpy/vnpy_futu` | 2022-11 | **当前首选**：账户现成，模拟盘免费 |
| 长桥 | 官方 OpenAPI（longport SDK 5.0） | 第三方 `BrokerQL/vnpy_longbridge` | 2024-03 | 需改造，已写大半，暂停 |
| 复星 | 官方 OpenAPI（`fsopenapi`），需在 App 申请 | 无 | — | 备选，需从零写网关 |
| 致富 | 未找到面向个人的公开 API | 无 | — | 不可用 |
| 腾达 | 未找到公开 API | 无 | — | 不可用 |
| 贝塔 | 无法确认，未查到 API | — | — | 不可用 |
| 盈透 IB | TWS API，需本地 IB Gateway | 官方 `vnpy/vnpy_ib` | 2026-10 | 中长期选项，见 4.4 |

其他 vn.py 官方插件（供参考）：`vnpy_ctp`（国内期货，2026-10，有 SimNow 仿真）、`vnpy_xtp` / `vnpy_tora`（A 股，需券商开通权限）。

### 4.3 当前决策
- **第一阶段使用富途模拟盘**验证整条链路。
- 长桥改造暂停，代码保留。
- 加密货币使用 `vnpy_binance`（币安测试网）。


---

## 5. 当前工程状态

### 5.1 目录结构（`C:\Users\mage\Documents\workplace\invest`）

| 路径 | 说明 |
|---|---|
| `vnpy/` | vn.py 主仓库（`git clone --depth 1`），4.5.0，以 `-e` 安装 |
| `vnpy_futu/` | 富途网关官方插件，原样 clone，以 `-e` 安装 |
| `vnpy_binance/` | 币安网关（veighna-global），原样 clone，以 `-e` 安装 |
| `vnpy_longbridge/` | 长桥网关第三方插件原始代码（只读参考） |
| `quant-trader/` | **自有 git 仓库**，用于存放需要改造的代码 |
| `.venv/` | Python 3.12 虚拟环境，所有插件共用 |

### 5.2 环境
- Python 3.12（`py -3.12`），系统代理 `http://127.0.0.1:7890`。
- pypi.org 直连 SSL 失败，**安装依赖使用清华镜像**：`-i https://pypi.tuna.tsinghua.edu.cn/simple`。
- 已安装：`vnpy 4.5.0`、`longport 5.0.0`、`futu-api 10.12.7208`、`vnpy_rest`、`vnpy_websocket`、`vnpy_ctastrategy`。
- 导入验证通过：`vnpy`、`vnpy_binance`、`vnpy_futu`、`vnpy_longbridge`。

### 5.3 quant-trader 仓库
- `9ca021b`：基线提交，导入 `BrokerQL/vnpy_longbridge@f543126`（Apache-2.0）原始代码。
- 未提交：`vnpy_longbridge/longbridge_gateway.py` 已按 longport 5.0 重写（见 6.2）。
- 待清理：`__all__` 中多余的 `date`；`longbridge_datafeed.py` 尚未适配。

---

## 6. 各插件兼容性评估

### 6.1 vnpy_futu（静态评估，未连 OpenD 实测）
可导入；`send_order` 符合 vn.py 约定；委托/成交走推送。发现的问题：

| # | 问题 | 影响 | 优先级 |
|---|---|---|---|
| 1 | 所有时间戳按 `Asia/Shanghai` 处理 | 美股 tick/K 线时间偏差 12–13 小时 | 高（做美股必修） |
| 2 | `query_history` 使用 pandas 2.x 已删除的 `DataFrame.append` | 历史数据需翻页时崩溃 | 高 |
| 3 | 连接参数"环境"默认 `REAL` | 误连实盘风险 | 高 |
| 4 | 不识别 A 股通代码；一个连接只能接一个市场 | 港股/美股需分别连接 | 中 |
| 5 | `query_history` 仅支持 1 分钟 K 线 | 日线等需另行实现 | 中 |
| 6 | `send_order` 失败时返回空字符串，未推送 REJECTED | 策略无法感知拒单 | 中 |

处理方式：先连 OpenD 模拟环境实测，确认报错后在新仓库中修改（遵循"需改造则新建 git 仓库"的约定，可并入 `quant-trader` 或单独建仓）。

### 6.2 vnpy_longbridge（暂时不动）
| 问题 | 原因 |
|---|---|
| 连接即报错 `TypeError: cannot create 'builtins.Config' instances` | longport 5.0 删除了 `Config(...)` 构造器，需用 `Config.from_apikey(...)` |
| 订阅报错 | `QuoteContext.subscribe` 删除了第三个参数 |
| 下单不符合 vn.py 约定 | 直接返回券商订单号，未推送 `OrderData` |
| 导入时全局修改 vn.py UI 表格列 | 影响同时加载的其他网关 |
| 每秒轮询 4 个接口、每个行情推送同步请求盘口 | 易触发限流（交易 API：30 秒内 ≤30 次） |
| 无模拟盘开关 | — |


---


---




## 附录

### 此前tyn所在私募使用的是tradingview
Reddit 用户自述 TradingView 通常约 0.5–3 秒，最差遇到过约一分钟， Webhook 到执行服务器，平时 3–5 秒，高峰 10–15 秒，还遇到未触发，因而改成自建引擎。
https://www.reddit.com/r/TradingView/comments/1xsuqdq/api_delay_on_a_standard_copy_trading_app/?solution=acc733704fefc3bdacc733704fefc3bd&js_challenge=1&jsc_token=2824be10929bdc604753c70a67a1c33128ead58d2b0eadacce18b38a288f11a5&jsc_orig_r=&utm_source=openai
https://www.reddit.com/r/algotrading/comments/1lj907y/its_worth_the_effort/?utm_source=openai

### 为什么是vnpy？什么是vnpy

![vnpy-architecture.svg](vnpy-architecture.svg)

vn.py 本身是一个通用型框架，负责的是事件分发和委托管理，它把底层的网络通信、订单状态维护都封装好了。让开发者可以专注于图中“NVDA 策略”里“突破入场、盘中止损”这类逻辑本身。
对于中低频 CTA 策略（比如图中 NVDA 策略的“突破入场、盘中止损”），信号触发频率本身就不高，vn.py 带来的延迟（通常在毫秒级）完全在可接受范围内。有用户实测，把 vn.py 部署到云服务器后，连 CTP 的行情延迟能从家庭宽带的 30-50ms 降到个位数毫秒，对中低频策略“影响不大”。

大公司（尤其是高频交易机构）重构策略引擎，不是不写策略，而是把“策略逻辑”和“执行路径”深度绑定，追求微秒甚至纳秒级的确定性。这和你用 vn.py 写 Python 策略是两种完全不同的工程范式：

延迟量级完全不同：vn.py 的毫秒级延迟，对高频策略可能是致命的。大公司追求的是微秒级。例如，有低延迟引擎能把端到端延迟压到 46 微秒，比传统方式快 20 倍；在 FPGA 硬件加速方案中，延迟甚至能压到 微秒级甚至更低，且抖动极小。

重构的是“执行基础设施”：他们重构的往往不是策略的“买卖判断逻辑”，而是承载这个逻辑的执行环境。这包括：用 C++/Rust 甚至 FPGA 替代 Python 解释器；用无锁队列、CPU 亲和性绑定、内核旁路网络来消除操作系统调度和网络协议栈的开销；把策略逻辑直接编译到硬件里运行，完全绕过 CPU 的软件调度。

策略研究依然重要：大公司有专门的研究员负责挖掘因子、构建模型，这和写策略是一体的。他们的“重构引擎”是为了让研究员的想法能以最快的速度、最小的滑点落地，而不是让研究员去干写 C++ 的活。理想状态下，研究员用脚本写的策略逻辑，能直接由低延迟引擎执行，无需人工转写
