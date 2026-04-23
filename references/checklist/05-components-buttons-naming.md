# Part 3. 基础元素文案规范：按钮与命名

当任务涉及按钮、操作入口、页面/模块/导航命名时，读取本文件。

## 1. 按钮 Button

### 核心要求

- 按钮必须具备明确指向性，让用户能预判点击结果
- 要和当前场景上下文呼应，降低理解成本
- 尽量以动词开头
- 优先使用 `{动词 + 名词}`
- 在不损失清晰度的前提下尽量简短

### Do

- `Create Order`
- `Cancel Order`
- `Do Not Cancel | Cancel Order`
- `More`
- `Save & Next`
- `View Exception Reason`

### Don't

- `Create`
- `Confirmation`
- `Cancel | Confirm`
- `View More Detail`
- `Save&Next`
- `Click Here to view exception reason`

### 禁忌

- 不用描述动作本身的废话
- 不用不必要的否定式词组
- 不用字符代替按钮 icon
- 英文按钮里避免全角标点和多余标点

## 2. 常用按钮词选择

### Save / Submit / Confirm

- `Save`：保存配置、修改系统数据、临时保存前端数据
- `Submit`：提交到数据库、审批流、正式提交单据
- `Confirm`：轻量交互确认、多选确认；不建议用于数据库提交

### Create / Add

- `Create`：从 0 到 1 创建对象
- `Add`：向已有容器中加入已存在对象

### Delete / Remove

- `Delete`：从数据库删除
- `Remove`：从容器中移出，不代表数据库删除

### Import / Upload

- `Import`：通过模板文件把数据导入数据库
- `Upload`：上传文件但未必写入数据库
- 大批量动作优先 `Mass + Verb`

### Export / Download

- `Export`：从数据库导出
- `Download`：从服务器下载到本地
- 若格式明确，可写 `Export as CSV`
- 下载建议写 `{Download + 内容名}`

### Edit / View

- 修改统一优先 `Edit`
- 详情查看统一优先 `View`
- 避免 `View Detail`

### OK / Accept

- `OK`：确认已阅读一般信息
- `Accept`：接受协议、合同或条款

### Cancel / Withdraw / Undo

- `Cancel`：大部分取消、关闭弹窗
- `Withdraw`：撤回申请或单据
- `Undo`：撤销上一步操作

### Previous / Next / Go to

- `Previous`：上一步，避免 `Back / Last Step`
- `Next`：下一步
- `Go to`：跳转前缀，避免 `Jump to / Link to / Open`

### Login / Logout

- 统一使用 `Login / Logout`
- 不用 `Log In / Log Out / Sign In / Exit / Quit`

### Mass

- 批量操作前缀统一优先 `Mass`
- 避免 `Batch / Bulk`

## 3. 命名 Naming

### 功能命名原则

- 具体准确表达功能特性
- 使用目标用户熟悉的词汇
- 非必要不使用共识度低的缩写
- 当命名无法单独表达完整含义时，可用副标题补充

### 一致性要求

- 用词一致
- 单复数规则一致，默认建议导航用单数
- 尽量使用名词属性词组

### Do

- `Return to Supplier`
- `Warehouse Config`
- `Inventory Health Config`
- `Product`
- `Order`
- `Shop Settings`
- `Orders`

### Don't

- `RTS Mgmt.`
- `Inventory Health Setting`
- `Products`
- `Set Up My Shop`
- `My Order Management`

### 其他要求

- 同一导航层级避免父子同名
- 子级命名尽量比父级更具体
- 非官方独立业务命名尽量避免滥用 `Shopee`
- 要考虑不同地区文化语义，避免用法冲突

## 4. 审查清单

- 这是动作按钮还是功能命名？
- 动词和名词是否用对了？
- 当前按钮是否能让用户预判点击结果？
- 是否出现了空泛的 `Confirm / Submit / Open / More Detail`？
- 同一平台里是否出现同义不同写法？
- 是否因为追求短而丢掉了对象？
