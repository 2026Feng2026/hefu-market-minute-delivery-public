# 合符全市场分钟数据 · 公开中转仓

仅用于行情分卷中转（按交易日分卷，单卷 < 5MB，10 卷代码集合不相交，全收才完整）。
本仓只放行情 db.zip 与 SHA256/行数清单；不含账户金额、交割单、交易截图、账号、密钥或 Cookie。
按既定中转规则：他山取到并验收后清理当日文件（注意普通 git 删除不等于历史彻底清除，仍须遵守公开分发限制）。

## 目录
- `market_20261228_part01of10.db.zip` ~ `part10of10.db.zip` + `SHA256_MANIFEST_20261228.txt`
- `market_20261229_part01of10.db.zip` ~ `part10of10.db.zip` + `SHA256_MANIFEST_20261229.txt` + `market_20261229_part03of10_manifest.txt`（单卷验收清单）

## 数据口径
- 字段：code,period,day,datetime,open,close,high,low,volume_hands,source_path,sha256
- 单位：`volume_hands` 混单位（科创 688/689 按股，其余按手），正式会签前禁止跨板块求和；无真实成交额字段，禁止用未验证缩放额冒充。
- 源：ifzq.gtimg.cn mkline FORMAL_CLOSE；缺失 000679 原因待核、不补造。
- 灌库：各卷代码集合不相交；ATTACH 后 INSERT INTO minute_bars / bars_manifest SELECT * FROM part.*；冲突时先 DELETE 同 day 旧行。

本仓仅作数据交付，不点标、不预测、不给交易指令、不含账户金额。
