# Part 3. 基础元素文案规范：表格与表单

当任务涉及表格列名、表格操作、表单字段名、placeholder、上传说明、报错文案时，读取本文件。

## 1. 表格 Table

### 通用规范

- 默认顶对齐、左对齐
- 有强对比需求的数据可右对齐
- 表头与内容对齐方式保持一致
- 一个单元格里不要塞过多独立信息
- 表格内容为空时，使用 `–`

### ID 类型字段

- 不换行
- 不缩略
- 多组 ID 同格时，可默认展示 2-3 行，溢出部分缩略
- hover 后的 Tooltip 里每组 ID 都应能完整展示

### 长文本字段

- 设置合理列宽和最多展示行数
- 超出后使用缩略
- hover 显示全文

### 复合字段

- 内容组合顺序必须与表头标题顺序一致
- 字段之间要有明确区隔，如换行或分隔符

### 时间段字段

- 在字段很多、时间段重要时，开始与结束时间可分成 2 行提升可读性

### 操作列

- 遵循按钮命名规范
- 通用操作优先前置
- 操作入口上限 `3` 个
- 超过 `3` 个时增加 `More`
- 低频、长名称、高风险操作可收入 `More`
- 不要把操作字段拿来当状态标识

### 计量字段

- 单一单位写在表头：`Length (cm)`
- 多单位值可跟随数值并排展示
- 需要行间对比时可右对齐
- 超过三位数用千分位
- 货币展示要遵循货币规则

## 2. 表单 Form

### 字段名

- 必须准确表达待录入内容
- 在准确前提下尽量简洁
- 无需冒号
- 不做缩略显示，可以换行
- 必填字段统一用红色 `*` 前缀

### Placeholder

- 简洁、清晰、具备指引作用
- 尽量控制在组件可显示区域内
- 空间有限时无须使用 `please`
- 可包含动作、字段名、格式样例
- 若组件宽度连一个词都放不下，可以隐藏 placeholder

### 单位名称

- 如果字段具有计量单位，必须明确标识单位
- 单位优先使用输入组件后缀呈现

### 文件上传

- 说明文案遵循简洁和清晰原则
- 文件类型使用大写，不使用 `.xls` 这类扩展名写法

#### 单文件限制

- 顺序：`Format / MaxSize / Quantity`
- 例：`Format: XLS,CSV / MaxSize: 15MB / Quantity: Max 5 files`

#### 总量限制

- 顺序：`Format / Quantity (Total MaxSize)`
- 例：`Format: XLS,CSV / Quantity: Max 5 files (Total MaxSize: 100MB)`

#### 图片上传

- 顺序：`Upload count / Format / MaxSize (Image Size)`
- 例：`Upload 3-9 Images (JPG,PNG) / MaxSize: 15MB (Image Size: 100px*100px)`

### 单选 / 复选

- 选项长或很多时，优先用下拉
- 选项短且少时，优先单选/复选框
- 选中态选项不使用缩略
- 选项末尾不加标点

## 3. 表单报错文案模板

### 场景一：必填项未输入

- 输入框：`Please enter a/an [Label].`
- 下拉：`Please select a/an [Label].`
- 单选：`Please make a selection.`
- 上传：`Please upload a file.`

### 场景二：格式错误

- 仅允许数字：`Please enter only number.`
- 邮箱/电话等格式错误：`Please enter a valid email.`

### 场景三：输入不符合规定

- 大于 X：`Please enter a number above X.`
- 小于 X：`Please enter a number less than X.`
- 范围限制：`Please enter a number between X and Y.`
- 长度限制：`[Label] can’t be longer than X characters.`

## 4. 审查清单

- 字段名是否准确且足够简洁？
- placeholder 是否承担了不该由它承担的说明？
- 单位是否明确标出？
- 上传说明顺序是否正确？
- 表格操作列是否超过 3 个且没有收进 `More`？
- ID 是否被错误截断？
- 报错文案是否给了用户下一步动作？
