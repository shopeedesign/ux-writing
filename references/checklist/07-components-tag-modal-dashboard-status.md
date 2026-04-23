# Part 3. 基础元素文案规范：标签、Modal、看板、状态

当任务涉及 Tag、状态标签、弹窗、看板数据卡片、状态反馈时，读取本文件。

## 1. 标签 Tag

- 保持简短，尽量单行，不做缩略
- 内容语义与样式语义必须匹配
- 若需解释，可通过 hover + Tooltip
- 不要单独使用认知度低的 icon 作为标签

### 审查重点

- 标签文本是否过长
- 样式颜色是否和文案语义相符
- 是否把详细信息误塞进 tag

## 2. 模态框 Modal

### 通用要求

- 标题命名遵循 Naming 规范
- 标题要能呼应上文、概括下文
- 对话框尺寸以内容可读性为先
- 内容溢出时应默认可滚动
- 二次确认文案要简洁直接
- 确认按钮应与被确认动作关联
- 长文本建议分段或列表展示
- 表单布局和对齐方式保持一致

### 常见二次确认场景

#### 1）提交前提醒检查

- 标题：`Confirm`
- 内容：`Are you sure to do sth?`

#### 2）指引下一步操作

- 标题：`Notice`
- 内容：事实陈述 + `please ...`

#### 3）操作后有严重后果

- 一般警告：
  - 标题：`Notice`
  - 内容：`Please notice that ...`
- 严重警告：
  - 标题：`Alert`
  - 内容：`Once ... it will ...`
- 高风险动作：
  - 标题直接写核心动作，如 `Remove All Parameters`
  - 内容直接说明风险和不可逆性

#### 4）可能导致用户流失的操作

- 通过二次确认挽留用户
- 但不要滥用，否则会增加流程复杂度

## 3. 看板 Dashboard

- 数据统计项命名要与平台其他场景一致
- 指标样式语义统一，例如绿色=健康、红色=风险
- 非通识缩写需要帮助说明
- 若同一卡片只有一种单位，可把单位写在标题后或与数值并排，但同平台要统一
- 若同一卡片存在多种单位，单位必须跟随对应数值展示
- 单位应使用标准国际单位，避免地区化口语单位
- 数值排版要考虑极值和本地化长度
- 超过千位的数值使用千分位

### Do

- `Net Quantity Sold (Pcs)`
- `36.5k orders`
- `21,832,351,094`

### Don't

- `3.65w orders`
- `21832351094`
- 把长数值硬折成难以识别的多行

## 4. 状态 Status

### 原则

- 清晰、易懂，避免技术化
- 能给后续操作就给后续操作
- 被动系统状态避免以用户为主语

### Do

- `Page Not Found`
- `Network Error | Refresh`
- `No Invoice`

### Don't

- `Error 404`
- `Network Error`
- `You haven't received any invoice`

### 常见状态文案

- `No Data`
- `Page Not Found`
- `No Search Result`
- `System Upgrading`
- `Pending Approval`
- `Processing`
- `Ongoing`
- `Arrived`
- `Rejected`
- `Expired`
- `Successful`
- `Failed`
- `Partial Success`
- `Created Successfully`
- `Creation Failed`
- `Normal`
- `Banned`
- `Available`
- `Unavailable`

## 5. 审查清单

- Tag 是否过长或承担了详情说明？
- Modal 标题是否过泛，如只有 `Edit`、`Confirm`？
- 确认按钮是否应该用更具体的动作名？
- 看板指标是否用了地区性或不标准单位？
- 状态文案是否只陈述事实而没有给动作？
- 状态是否过于技术化，用户难以理解？
