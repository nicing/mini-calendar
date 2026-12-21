# 节假日数据更新

App 每 7 天读取一次：

`https://general.lesignstatic.com/config/jiaqi.json`

接口的 `vacation` 会在客户端转换为日期记录：`start...end` 为放假日期，`holiday` 为节日当天，`occupied` 为补班日期。春节假期中的除夕会单独标注；`plans` 仅为拼假建议，客户端完全忽略。接口 `version` 必须单调递增，否则客户端不会覆盖已有数据。

远程数据经过完整格式和日期校验后才写入本地缓存。离线、超时、格式错误、日期冲突或版本未更新时继续使用上一次有效缓存；`Data/holidays.json` 是随 App 打包的离线兜底。

## 发布流程

1. 先核对国务院公布的正式年度通知，不要把预测日期写入 `start`、`end` 或 `occupied`。
2. 发布新安排时更新接口的 `vacation`，并将顶层正整数 `version` 增大。需要回滚错误日期时同样必须发布更大的 `version`。
3. 未公布完整安排的未来节日可只提供 `holiday`、`name` 和 `year`；客户端仍使用本地节日规则，不据此推测连休或补班。
4. 数据上线后运行 `.build/MiniCalendar.app/Contents/MacOS/MiniCalendar --self-test-holiday-sync`，验证实际下载、转换及离线缓存。

客户端只接受已知节日名称、有效的 `YYYY-MM-DD` 日期、最长 31 天的区间，以及不与放假日冲突的补班日。接口结构或日期语义发生不兼容变化时需要更新 App。

## 日期来源

- [2025 年安排](https://www.gov.cn/zhengce/zhengceku/202411/content_6986383.htm)
- [2026 年安排](https://www.gov.cn/zhengce/content/202511/content_7047090.htm)
- 农历日期使用 macOS Chinese Calendar，并按中国时区的民用日期计算节日，跳过闰月中的同月同日。
- [`Resources/qingming.json`](../Resources/qingming.json) 的 2025–2100 年清明日期逐年提取自[香港天文台文字对照表](https://www.hko.gov.hk/tc/gts/time/conversion1_text.htm)，例如 [2027 年](https://www.hko.gov.hk/tc/gts/time/calendar/text/files/T2027c.txt)。此表只确定节日当天，不代表中国内地年度调休安排。
