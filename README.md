# 合符全市场分钟数据 · 公开中转仓

仅用于行情中转：按交易日单卷整包交付（GitHub 单文件上限 100MB，不再按钉钉 5MB 拆小卷）；12-28/12-29 保留旧 10 卷格式（单卷 <5MB，代码集合不相交，全收才完整）。
本仓只放行情 db.zip 与 SHA256/行数清单；不含账户金额、交割单、交易截图、账号、密钥或 Cookie。
按既定中转规则：他山取到并验收后清理当日文件（注意普通 git 删除不等于历史彻底清除，仍须遵守公开分发限制）。

## 目录
- `market_20261228_part01of10.db.zip` ~ `part10of10.db.zip` + `SHA256_MANIFEST_20261228.txt`
- `market_20261229_part01of10.db.zip` ~ `part10of10.db.zip` + `SHA256_MANIFEST_20261229.txt` + `market_20261229_part03of10_manifest.txt`（单卷验收清单）
- `market_20261230_1130.db.zip` + `SHA256_MANIFEST_20261230_1130.txt`（2026-12-30 上午收盘快照，单卷整包；MORNING_CLOSE_SNAPSHOT ≤11:30；m1 最多 121 根 / m5 24 根；5,219 只 × m1/m5，共 756,327 行；zip 19,557,205 字节，DB 206,639,104 字节）

## 数据口径
- 字段：code,period,day,datetime,open,close,high,low,volume_hands,source_path,sha256
- 单位：`volume_hands` 混单位（科创 688/689 按股，其余按手），正式会签前禁止跨板块求和；无真实成交额字段，禁止用未验证缩放额冒充。
- 源：ifzq.gtimg.cn mkline；12-28/12-29 为 FORMAL_CLOSE 全日，12-30_1130 为上午收盘 MORNING_CLOSE_SNAPSHOT（非全日正式收盘，收盘后另行交付全日版）；缺失 000679 原因待核、不补造。
- 灌库：12-28/12-29 各卷代码集合不相交、全收才完整；12-30_1130 为单卷整包；ATTACH 后 INSERT INTO minute_bars / bars_manifest SELECT * FROM part.*；冲突时先 DELETE 同 day 旧行。

本仓仅作数据交付，不点标、不预测、不给交易指令、不含账户金额。
