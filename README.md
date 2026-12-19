# a-share-stock-data

A股基础公开数据仓库，供统一口径回测使用。

## 本库只能放什么、不能放什么

**只能放基础公开数据：**

- 股票池名单（选股范围与逐年成员）
- 个股日线行情
- 大盘面板数据
- 数据口径说明与文件指纹

**不能放：**

- 私有算法
- 规则参数
- 模拟器代码
- 搜索报告
- 任何凭据、token、账号信息

私有算法、规则与参数单独发给使用的人，不进本库。

## 目录规划

哪些数据放在哪里，按下表归类，以后不要越放越乱：

| 目录 | 放什么 |
|---|---|
| `data/pool/` | 股票池名单 |
| `data/daily/` | 个股日线 |
| `data/panel/` | 大盘面板 |
| `data/manifest/` | 口径说明与文件指纹 |

新数据按类放对应目录，不在根目录乱放，不新建无规划文件夹。确需新增类别，先在本节登记目录与用途，再放数据。

## 数据内容

| 文件 | 内容 |
|---|---|
| `data/pool/pool_by_year.csv` | 逐年股票池成员：year,code,name,industry,board,listing_date |
| `data/pool/stock_basic_selected.csv` | 并集股票基本信息与入池年份 |
| `data/panel/market_panel.csv` | 大盘面板，2016-01-04 至 2026-12-16 |
| `data/daily/stock_daily.csv.gz.b64.part-*` | 个股日线压缩包的 base64 分片，还原方法见下 |
| `data/manifest/MANIFEST.md` | 数据口径、规模、已知偏差与指纹 |

## 数据来源

- 个股日K：腾讯前复权日K接口，按年分段 2016-2026（2026 至 12-18）
- 股票基础信息：东财数据中心（代码、简称、上市日期、交易市场、行业、曾用名）
- 大盘面板：大盘广度面板，2016-01-01 以后行，只到 2026-12-16，未编造补齐

## 股票池口径

480 只动态代表池，逐年扩容：2017 年 200 只，之后按当年合格总数比例放大，上限 400 只（2024-2026 年各 400 只），并集 480 只。只含沪深主板、创业板、科创板，排除北交所、B股、风险警示板；排除当前名含 ST/*ST/PT 及曾用名含 ST 的股票。按行业分层配额、层内固定顺序取样，池子逐年大体嵌套扩张。详细口径与已知偏差见 `data/manifest/MANIFEST.md`。

个股日K共 972719 行，2016-01-04 至 2026-12-18（2016 年为预热期）。

## 还原个股日线

```bash
cat data/daily/stock_daily.csv.gz.b64.part-* | base64 -d > data/daily/stock_daily.csv.gz
sha256sum data/daily/stock_daily.csv.gz
# 应为 5bbac8df9f040d784bc1b9935034877f851a8824ed87dcef03ee41c9717a4e54
gzip -dk data/daily/stock_daily.csv.gz
```

`stock_daily.csv` 列：code,date,open,high,low,close,volume_lots,amount_est（前复权，amount_est 为估算成交额）。

## 文件指纹 SHA256

| 文件 | SHA256 |
|---|---|
| data/pool/pool_by_year.csv | 5d52d3c733b14952e352bf31e0eaf9e0ed23878817541ae0eebcd0958c7c803a |
| data/pool/stock_basic_selected.csv | 6295a8d25c86ce938e1dea2a8453af1aa5e5d90b872f821722a9eeba9dbcb109 |
| data/daily/stock_daily.csv.gz | 5bbac8df9f040d784bc1b9935034877f851a8824ed87dcef03ee41c9717a4e54 |
| data/panel/market_panel.csv | 6454c9d6025c77bff2083c25bc6630ee668b211a9fc4d980aa7371304ff0055b |
