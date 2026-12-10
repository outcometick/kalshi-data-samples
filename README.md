# Kalshi Crypto Markets — Market Data

Market data for **Kalshi** crypto markets (15-minute and hourly series), collected
24/7 directly from Kalshi's own feeds: the order book over WebSocket, the trade tape,
the market list with settlement labels, and the CF Benchmarks indexes the markets
settle on. This repository hosts a **free sample**; the full dataset is sold on
[outcometick.com](https://outcometick.com/kalshi-data).

本仓库提供 **Kalshi** 加密市场（15 分钟与小时系列）数据的**免费样本**：WebSocket 盘口、
成交、带结算标签的市场表，以及这些市场结算所用的 CF Benchmarks 指数。完整数据集在
[outcometick.com](https://outcometick.com/zh/kalshi-data) 出售。

> Kalshi is a **separate venue** from Polymarket and Predict.fun and is never mixed into
> their datasets. For those, see
> [`polymarket-data-samples`](https://github.com/outcometick/polymarket-data-samples) and
> [`predict.fun-data-samples`](https://github.com/outcometick/predict.fun-data-samples).
>
> Kalshi 与 Polymarket、Predict.fun 是不同场子，独立采集、独立出售，绝不混装。

## Sample / 样本

**[Download the sample bundle](https://github.com/outcometick/kalshi-data-samples/releases/latest/download/kalshi-data-samples.tar.gz)**
— taken from the UTC day **2026-12-09**.

```bash
curl -L https://github.com/outcometick/kalshi-data-samples/releases/latest/download/kalshi-data-samples.tar.gz | tar xz
```

It unpacks to `kalshi-data-samples/`, laid out exactly like the paid archive
(`data/kalshi/{orderbook,trades,index,markets,gaps}/…`), plus `manifest.json`.

### This sample is NOT a complete day / 本样本不是完整的一天

A full day of the order book is too large for a sample (the BTC 15-minute book alone is
about 1.6 GB compressed per day), so:

| dataset | in the sample | complete? |
|---|---|---|
| `orderbook` | KXBTC15M and KXETH15M only, **the first 2 hours of the day** (`recv_ms` in [2026-12-09T00:00:00Z, 2026-12-09T02:00:00Z)), a contiguous prefix of the paid file | **no — truncated** |
| `markets` | markets of the 33 sold series only | **no — filtered** |
| `trades` | every sold series that traded that day (22 files), whole day | yes, byte-identical |
| `index` | the settlement indexes of the 7 sold assets (BTC ETH SOL XRP DOGE BNB HYPE), whole day | yes, byte-identical |
| `gaps` | every recorded stretch of a stream not received, whole day | yes, byte-identical |

盘口全天太大（仅 BTC 15 分钟盘一天压缩后约 1.6 GB），所以盘口只含 KXBTC15M 和 KXETH15M、
**当天 UTC 00:00 起连续的前 2 小时**；市场表只保留在售的 33 个系列；
成交、指数、断档文件是整天、与付费归档逐字节相同。

`manifest.json` says, for every file, whether it is complete, its row count, the time range
it covers, and its SHA-256. For the truncated and filtered files it also gives the
row count, size and SHA-256 of the full paid file they were cut from; their lines are
byte-identical to that file, only rows are removed. In the paid archive every file is
the whole UTC day.

`manifest.json` 逐个文件写明是否完整、行数、时间范围和 SHA-256；截断/过滤的文件另附其
来源（付费完整文件）的行数、大小与 SHA-256——每一行与来源逐字节相同，只是删去了行。付费
归档里每个文件都是完整的 UTC 一天。

> **The data is in the Release, not in the git tree.** *Code → Download ZIP* gets you the
> documentation only.
>
> **数据在 Release 里，不在 git 仓库里。** 点 *Code → Download ZIP* 只能拿到文档。

### Verify / 校验

```bash
cd kalshi-data-samples
node -e 'const m=require("./manifest.json");for(const f of m.files)console.log(f.sha256+"  "+f.path)' | sha256sum -c
```

## More / 更多

- What each field means and how the feeds are captured:
  [Kalshi market data](https://outcometick.com/kalshi-data) /
  [Kalshi 历史数据说明](https://outcometick.com/zh/kalshi-data)
- Public settlement audit: [outcometick.com/kalshi-settlement-audit](https://outcometick.com/kalshi-settlement-audit)
- Contact / 联系: [support@outcometick.com](mailto:support@outcometick.com) · [Discord](https://discord.gg/ZDMqkptwm5)
