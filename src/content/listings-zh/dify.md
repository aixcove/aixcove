---
title: Dify
date: '2026-04-19T14:42:28'
modified: '2026-12-12T01:30:00Z'
slug: dify
description: Dify 是开源平台，用于可视化 AI 应用工作流、RAG、智能体与模型集成。本文讲实际操作优势、限制与自托管要点。
categories:
- ai-agents
wpId: 638
image: /uploads/2026/04/dify-4.jpg
featured: false
---
<h2>2026 年 12 月更新，分清云版配额与安全公告</h2>
<p>本页于 2026-12-12 对照 Dify 的<a href="https://dify.ai/pricing" rel="nofollow noopener">现行价目表</a>、<a href="https://dify.ai/blog/dify-cloud-plan-updates-december-2026" rel="nofollow noopener">套餐调整公告</a>及<a href="https://dify.ai/blog/dify-cloud-model-plugins-security-update" rel="nofollow noopener">12 月 11 日安全通告</a>复核。Professional 和 Team 目前展示的工作区年费仍为 590 美元和 1,590 美元。下面的新配额有明确生效日，今天不能全部当作已经执行的限制。</p>
<p><strong>2026-12-17 起</strong>，API 与 Web App 共用工作区每分钟请求上限，Sandbox 为 50 RPM，Professional 为 300，Team 为 600；Team 知识文档额度从 1,000 增至 5,000。届时新建的 Sandbox 每自然月有 500 次 App Runs，Trigger Events 总额度为 1,000 次且不按月重置。此前创建的 Sandbox 保留 3,000 次总触发额度，其每月 500 次 App Runs 限制到 <strong>2027-01-01 00:00 UTC</strong> 才开始。自己带模型 API Key 也会消耗 App Runs。付费档目前没有月度 App Runs 上限，但仍有 RPM 限制，不能继续笼统宣传付费 API 无任何速率限制。</p>
<p>另一份公告涉及 <strong>2026-12-08 至 12-10（UTC）Dify Cloud</strong> 的部分模型插件遭未授权修改，存在模型供应商 API Key 暴露风险。官方称已隔离受影响运行实例并恢复插件，通过 cloud@dify.ai 通知可能受影响的工作区所有者；收到相应通知的用户应撤销并轮换相关密钥，也检查其他复用该凭据的系统。官方明确说明，自托管 Community、企业本地部署、GitHub 插件源码及已发布的 Marketplace 插件不受本次事件影响。不能把云版事件扩大成所有自托管安装均被入侵，也不能在没有相应通知时断定某个账户受影响。</p>
<h3>部署私有知识库时要另算资源和权限</h3>
<p>现行<a href="https://docs.dify.ai/en/self-host/deploy/quick-start/docker-compose" rel="nofollow noopener">Docker Compose 指南</a>要求至少 2 核 CPU、4GiB 内存及 Compose 2.35.0 或以上；macOS 的 Docker Desktop 虚拟机建议至少分配 2 个 vCPU 和 8GiB 内存。部署时选择正式发布标签，并使用该版本配套的配置模板，避免照搬不匹配的 main 分支命令。当前文档还要求配置 Agent 本地沙箱令牌。对外开放前应更换数据库、Redis、沙箱、向量库和插件等凭据；已有数据库应先在数据库服务端改密码，再更新环境值。应用最低配置不包含本地模型权重和推理所需资源。</p>
<p><a href="https://github.com/langgenius/dify/blob/main/LICENSE" rel="nofollow noopener">仓库许可证</a>允许满足条件的商业使用，但将一个工作区定义为一个租户，多租户环境需取得书面授权，前端 Logo 与版权标识也受限制。内部部署并不能自动豁免任意多工作区托管或去品牌要求。本次仅核对公开文档与公告，没有声称重新部署、运行基准测试或完成安全审计。</p>

<h2>Dify 是什么</h2>
<p>Dify 是一个开源的 LLM 应用构建与运营平台，能做聊天助手、企业内部知识问答、基于自有文档的 RAG 检索，也能编排多步骤的 Agent 工作流。它把本来要自己拼装的东西——开发框架、向量库、各家模型 API、前端界面——整合进一个 Web 控制台：在这里设计应用、管理知识库、切换模型，最后以 API 或托管网页应用的形式发布。产品由 LangGenius 开发，源码在 <code>github.com/langgenius/dify</code>，既可以用官方云服务，也可以用 Docker 自托管。</p>
<h2>实际能用到什么</h2>
<ul>
<li><strong>可视化工作流编排。</strong>在画布上把 LLM 节点、条件分支、代码块、HTTP 请求和工具调用串成 Agent 工作流。不懂工程的人能看懂流程图，工程师在画布不够用时可以退回代码节点。</li>
<li><strong>RAG 管道。</strong>导入文档或同步数据源，选择索引模式，测试检索命中，再把知识库挂到任意应用上。注意高质量索引模式会快速消耗云版存储配额。</li>
<li><strong>模型支持广。</strong>数十家供应商的数百个闭源与开源模型：OpenAI、Anthropic、Gemini、xAI、Mistral、Llama 系列、通义，以及任何兼容 OpenAI API 的服务。密钥自己带。</li>
<li><strong>应用模板。</strong>聊天机器人、文本生成器、Agent 都有预置起点，另支持插件、定时和 Webhook 触发器来跑后台任务。</li>
<li><strong>插件市场。</strong>模型供应商、工具、数据源和 MCP 集成从市场安装，不必每个项目重新接线，团队还能跨应用复用审核过的插件。</li>
<li><strong>运营能力内置。</strong>日志、可提升为标准答案的标注、提示词对比、可观测性接口。应用见真实用户之后，这些才是最常用的部分。</li>
</ul>
<h2>定价：云版与免费自托管版</h2>
<p>Dify Cloud 按工作区计费，年付（比月付省约 17%）：</p>
<ul>
<li><strong>Sandbox（免费）。</strong>200 条消息额度用来试模型，1 名成员、5 个应用、50 篇知识文档、50MB 知识存储、日志保留 30 天。评估产品够用，跑正经业务不够。</li>
<li><strong>Professional，每年 590 美元/工作区。</strong>每月 5,000 条消息额度、3 名成员、50 个应用、500 篇知识文档、5GB 存储、每月 20,000 次触发事件、日志无限保留。</li>
<li><strong>Team，每年 1,590 美元/工作区。</strong>每月 10,000 条额度、50 名成员、200 个应用、1,000 篇文档、20GB 存储、触发事件不限量、优先处理。</li>
<li><strong>Enterprise（定制）。</strong>SSO、商业授权、多工作区、协商 SLA 和官方支持。</li>
</ul>
<p>有个细节要弄清：消息额度覆盖的是 OpenAI、Anthropic、Gemini、xAI、通义这些供应商的模型调用，额度用完后切换到自己的 API 密钥，token 费用直接向模型厂付。所以真实预算是套餐费加模型消耗。</p>
<p>Community Edition 是免费的自托管版本：公共仓库的全部核心功能、单一工作区、Docker Compose 部署。许可证基于 Apache 2.0 附加两条——未经书面授权不得用源码做多租户服务；使用其前端时不得移除或修改 Logo 和版权信息，除非购买商业授权。内部部署也要遵守工作区数量和前端标识的条件。</p>
<h2>适合谁</h2>
<p>Dify 适合同时养着好几个 AI 应用、又请不起平台团队的组织：统一公司内部助手建设方式的工具团队，没有 ML 工程师但要上线客服机器人的小组，以及维护多个客户项目、没法每次都交付裸代码的代理商。数据合规要求自托管的场景也合适。如果业务逻辑确实特殊，<a href="/zh/listing/langgraph/">LangGraph</a> 或 <a href="/zh/listing/langchain/">LangChain</a> 这类代码优先的方案控制力更强；想要更轻的可视化替代品可以看 <a href="/zh/listing/flowise/">Flowise</a>。</p>
<h2>需要知道的限制</h2>
<p>可视化编排有天花板。自定义逻辑重的工作流迟早会和画布较劲，需求特别怪的团队最后往往迁去代码框架。自托管意味着自己扛运维：Dify 是带数据库和队列的多容器架构，升级和资源规划都得自己来。云版的配额是实打实的——Professional 只有 3 个席位和 500 篇文档，多团队的组织按工作区计费会成倍增加。模型成本也不会消失，额度只是试用补贴，不是 token 余量。这些都不算暗坑，但承诺之前先把账算清楚。</p>
<h2>官方链接</h2>
<ul>
<li><a href="https://dify.ai" rel="nofollow noopener" target="_blank">dify.ai</a> — 产品、定价与云版注册</li>
<li><a href="https://github.com/langgenius/dify" rel="nofollow noopener" target="_blank">github.com/langgenius/dify</a> — 源码、Docker Compose 快速上手与许可证文本</li>
</ul>
