# Part 2. 通用格式规范：日期与时间

当任务涉及日期、时间、时间范围、相对时间、时区时，读取本文件。

## 1. 日期 Dates

### 英文日期

- 使用 `DD Month, YYYY`
- 页面空间有限时，月份可缩写为 `DD Mon, YYYY`
- 月份或日期为个位数时，补足两位数字

### 纯数字日期

- 按地区格式书写
- 设计稿中允许直接用 `YYYY/MM/DD` 作为展示格式
- 外部产品优先使用文字日期，而不是纯数字

### 禁止

- 不要写两位年份：`12 Jan, 22`
- 不要写成不完整补零的数字日期：`22/8/30`

## 2. 不同地区日期格式

- SG：`DD-MM-YYYY`
- ID：`DD-MM-YYYY`
- MY：`DD-MM-YYYY`
- PH：`DD/MM/YYYY`
- TW：`YYYY-MM-DD`
- TH：`DD-MM-YYYY`
- VN：`DD-MM-YYYY`
- BR：`DD/MM/YYYY`
- CN Mainland：`YYYY-MM-DD`

### 地区化提醒

- 越南月份写法为 `thg + 阿拉伯数字`
- 中文地区可写本地日期形式，如 `2022年1月6日`

## 3. 时间 Time

- 默认使用 `24` 小时制
- 若必须强调上午/下午，写 `3:00 PM`
- 时间与 `AM / PM` 之间保留一个空格
- 标注时区时统一使用大写 `GMT`

### Do

- `Created at 17:16`
- `Meeting is at 3:00 PM`
- `Yesterday at 17:16 GMT+8`

### Don't

- `Created at 17:16 PM`
- `Meeting is at 3 PM`
- `Yesterday at 17:16 gmt+8`

## 4. 正午与午夜

- 凌晨 12 点：`12:00 AM` / `00:00`
- 中午 12 点：`12:00 PM` / `12:00`

## 5. 时间范围

- 时间范围使用 en dash：`09:00 – 18:30`
- en dash 两侧各一个空格
- 日期时间范围空间不足时可换行展示

### 常见写法

- `26 Aug, 2022 – 30 Aug, 2022`
- `2022/08/26 – 2022/08/30`
- `26 Aug – 30 Aug, 2022`
- `08/26 – 08/30, 2022`

## 6. 相对时间

### 过去

- `Just now`
- `A minute ago`
- `X minutes ago`
- `1 hour ago`
- `X hours ago`
- `Yesterday`
- `Yesterday at 15:00`
- `X days ago`

### 将来

- `Shortly`
- `In 1 minute`
- `In X minutes`
- `In 1 hour`
- `In X hours`
- `Tomorrow`
- `In X days`

### 使用原则

- 消息、动态、新闻推送这类与“现在”关系强的场景，优先相对时间
- 超过一定时间后，优先切换成截断日期或精确日期

## 7. 时间段表达

### Last

- `Last X Days / Weeks / Months / Years`
- 表示从当前时间点往前推算

### Previous

- `Previous X Days / Weeks / Months / Years`
- 表示相对于某个选中时间段往前推算

### 不能混用

- 需要从“现在”往前算，用 `Last`
- 需要对比已选时间段的前一个周期，用 `Previous`

## 8. 时区 Time Zones

- 统一使用 `GMT`
- 印尼根据地区可能有 `GMT+7 / GMT+8 / GMT+9`
- CN Mainland、SG、MY、PH、TW 通常为 `GMT+8`
- TH、VN 通常为 `GMT+7`
- BR 通常为 `GMT-3`

## 9. 审查清单

- 日期格式是否与地区一致？
- 月份、日期是否补齐两位？
- 是否错误混用了 `AM/PM` 和 24 小时制？
- 时间范围是否使用 en dash，而不是 hyphen？
- `Last` 和 `Previous` 是否用对？
- 时区是否统一写成大写 `GMT`？
