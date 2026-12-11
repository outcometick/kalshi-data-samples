# Kalshi Crypto Markets — Market Data

Market data for **Kalshi** crypto 15-minute Up/Down markets, collected
24/7 directly from Kalshi's own feeds: the order book over WebSocket, the trade tape,
the market list with settlement labels, and the CF Benchmarks indexes the markets
settle on. This repository hosts a **free sample**; the full dataset is sold on
[outcometick.com](https://outcometick.com/kalshi-data).

本仓库提供 **Kalshi** 加密 15 分钟涨跌市场数据的**免费样本**：WebSocket 盘口、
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
— one real, unmodified UTC day (**2026-12-09**) of the BTC 15-minute series (`KXBTC15M`):
the full order book, the trade tape, the BRTI settlement index with its 1-minute
klines, the day's market/settlement table and the gaps file.

| file (inside the bundle) | rows | what |
|---|---|---|
| `data/kalshi/orderbook/KXBTC15M/KXBTC15M-kalshi-orderbook-2026-12-09.jsonl.gz` | 93,414,854 | order book over WebSocket: snapshot per market, then every delta, unthrottled |
| `data/kalshi/trades/KXBTC15M/KXBTC15M-kalshi-trades-2026-12-09.jsonl.gz` | 5,744,117 | every trade |
| `data/kalshi/index/BRTI/BRTI-kalshi-index-2026-12-09.jsonl.gz` | 86,371 | CF Benchmarks BRTI, the index BTC markets settle on |
| `data/kalshi/klines/BRTI/1m/BRTI-kalshi-klines-1m-2026-12-09.csv.gz` | 1,440 | 1-minute OHLC klines built from BRTI, with an update count (no volume) |
| `data/kalshi/markets/kalshi-markets-2026-12-09.jsonl.gz` | 679 | the day's markets of the 15-minute series on sale, with strike, result and settlement value |
| `data/kalshi/gaps/kalshi-ws-gaps-2026-12-09.jsonl.gz` | 14 | every stretch of a stream not received that day |

一个真实、未改动的 UTC 日（**2026-12-09**）的 BTC 15 分钟系列（`KXBTC15M`）：完整盘口、
成交、BRTI 结算指数及其 1 分钟 K 线、当天市场/结算表和断档文件。

> **The data is in the Release, not in the git tree.** Clicking *Code → Download
> ZIP* gets you the documentation and nothing else. This is deliberate: a
> half-populated archive would look valid and give wrong answers, so the
> repository ships either the whole day or none of it.
>
> **数据在 Release 里，不在 git 仓库里。** 点 *Code → Download ZIP* 只会拿到文档。
> 这是有意的：残缺的归档看起来正常却会给出错误结果，所以要么给完整一天，要么不给。

```bash
curl -L https://github.com/outcometick/kalshi-data-samples/releases/latest/download/kalshi-data-samples.tar.gz | tar xz
```

It unpacks to `kalshi-data-samples/`, laid out exactly like the paid archive
(`data/kalshi/{orderbook,trades,index,klines,markets,gaps}/…`). Every file is byte-identical
to the paid archive's; `manifest.json` gives each file's row count, time range and
SHA-256, so a sample verifies against a delivered bundle byte for byte.

解压得到 `kalshi-data-samples/`，目录结构与付费归档完全一致；每个文件都与付费归档逐字节
相同，`manifest.json` 写明每个文件的行数、时间范围和 SHA-256。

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
