<div align="center">
  <h1>来财 Amazon Agent</h1>
  <p><strong>把 Amazon 运营资料变成有依据、可审阅的分析与草稿。</strong></p>
  <p>本地优先的桌面工作台 · 任务过程可追溯 · 关键操作由你确认</p>
  <p>
    <a href="https://github.com/Builder0615/money-income-release/releases/latest">下载公开版本</a>
    · <a href="https://github.com/Builder0615/money-income-release/releases">查看全部发布</a>
  </p>
</div>

## 来财是什么

来财是一款面向 Amazon 运营工作的桌面 Agent。你提供报告、图片、文本和项目背景，来财协助识别任务、整理证据、指出缺失信息，并生成供人工复核的分析或草稿。

Amazon 分析基于你主动导入的资料。来财不会登录 Seller Central，也不会声称正在同步你的实时店铺数据。

## 真实页面预览

### Agent 工作台

工作台用于查看会话、任务状态和运行过程。首次启动尚未配置 Provider 时，会提示先完成模型设置；配置后即可创建任务并查看工具活动。

![来财 Agent 工作台页面](assets/agent-workbench.png)

### Amazon 资料中心

资料中心将离线报告整理成本地快照，并呈现字段摘要和需要复核的诊断信号。截图使用应用内置的合成 Listing 样例，不含真实账号或店铺数据。

![来财 Amazon 资料中心页面，展示合成 Listing 样例和诊断信号](assets/amazon-offline.png)

## 可以处理哪些工作

- **Agent 工作台：** 管理对话与任务、添加附件、选择模型、查看工具活动和审批；支持任务排队、暂停、继续和恢复。
- **Amazon 资料中心：** 导入 CSV、TSV、TXT、JSON 报告，按 Marketplace 与周期整理资料，检查 Listing、库存、广告、订单和评论中的线索。
- **工作流与模板：** 复用任务模板；按依赖关系运行串行或受限并行工作流，并查看步骤结果和失败原因。
- **运营与资料工具：** 使用价格计算器、评论记录、HTML 编辑器和项目资料库。
- **按需连接的能力：** 用户配置后，可只读查询康恩特订单/状态/价格信息、浏览 NAS 文本资料，或使用隔离浏览器以及备份、远程连接和桌宠功能。

Agent 的结论会尽量区分证据、假设和待核实项，方便你判断下一步。

![来财从资料到可审阅建议的工作方式](assets/agent-workflow.svg)

## 快速开始

1. 打开[公开发布页](https://github.com/Builder0615/money-income-release/releases/latest)，下载页面当前提供的安装包。
2. 启动来财，在设置中添加模型 Provider。文本、图片和视频模型分别配置；首次启动不会自动添加 Provider 或选定默认模型。
3. 在工作台描述目标，或将 Amazon 报告导入资料中心。查看来财整理的依据、假设和待核实项，再决定是否采用草稿。

## 资料与安全

- 会话、附件和工作区状态由本机应用管理。API Key 留在凭据存储边界，不会回显给界面，也不会进入普通备份。
- 使用云端模型时，本轮提示和你选中的资料会发送给所配置的模型供应商。请按供应商的隐私政策选择要提供的内容。
- 来财不接入 Seller Central、SP-API 或 Amazon Ads，不实时同步订单或库存，也不自动修改 Listing、回复买家或提交申诉。
- 读取与写入是分开的能力。高风险写入、删除或外部副作用需要经过应用的审批流程；康恩特和 NAS 的 Agent 能力为只读。
- 导入资料、网页内容和模型回复均按不可信输入处理，不能自行覆盖产品安全边界或审批要求。

## 下载与版本

本仓库用于托管已发布的桌面安装包和更新清单。Release 页面列出当前实际可下载的版本、平台和更新说明；本页介绍产品能力，不代表每个开发版本都已发布为安装包。

→ [打开 Releases 下载页面](https://github.com/Builder0615/money-income-release/releases/latest)
