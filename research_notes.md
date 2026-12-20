# GPT-6.3 Astra 调研笔记｜截止 2026-12-12（UTC+8）

## 研究口径
- 用户原称“GPT6.3a”。官方页面核实的完整名称为 **GPT-6.3 Astra**，发布日为 2026-12-11；API 模型 ID `gpt-6.3-astra`。
- 本笔记供文章内部核验使用，不随最终 HTML 交付。发布日期与产品事实以官方页面为主；官方评测标注为“OpenAI 公布”，第三方评测不与官方数字混用。

## 平台覆盖（15 个站点/平台；转载与同源不重复计权）
1. OpenAI 官方发布页、API 模型页、Persistent reasoning 文档、Deployment Safety Hub、官方 YouTube。
2. GitHub Changelog（Copilot 接入）。
3. Artificial Analysis（第三方综合评测与 X 评测串）。
4. Vals AI（第三方任务评估）。
5. Hacker News（开发者讨论）。
6. Reddit r/OpenAI（用户讨论）。
7. 36氪（量子位授权转载，作为媒体转述，不与量子位另计）。
8. 澎湃新闻（记者报道）。
9. YouTube 第三方测试（Nate Herk，完整字幕/文字稿已读；视频含 Higgsfield 赞助声明）。
10. B站（页面及简介已读，视频正文未核验，作为低/中可信度社区材料）。
11. X（Artificial Analysis 评测串；OpenAI 官方发布串同源官方口径）。
12. 知乎（回答正文已读，发布时间部分缺失）。
13. 新浪微博（3条首日体验正文已读）。
14. LINUX DO（主题与多条回复已读）。
15. 什么值得买（二手汇总，已打开部分原微博，不重复计权）。

## 官方一手事实
- 发布页：https://openai.com/index/introducing-gpt-6-3-astra/
  - 旗舰推理模型，开始在 ChatGPT 与 Codex 向 Plus、Pro、Business、Edu、Enterprise 用户陆续开放。
  - API 模型 ID：`gpt-6.3-astra`；标准/快速模式服务速度提高 25%。
  - 价格保持：每百万 token 输入 $8、缓存输入 $0.40、输出 $40。
  - Plus、Pro、Business 的 Astra 使用量相对 6.2 Astra 提高到 3 倍；不能推导所有套餐或所有账号即时可用。
  - 新增直接感知运动和声音的能力，发布演示展示音乐多机位分析与剪辑辅助。
  - 在 855 条网站提示词比较中，评审接近五分之四的比较偏好 Astra 产出；这是特定评测，不是用户满意度。
  - 官方表格：Terminal-Bench 4.1 为 67.3%、每任务 $4.40；Vals Code Migration v1.1 为 89.6%。这些是 OpenAI 公布的结果。
  - Persistent mode 在官方内部数学测试中从 max 67.3% 到每题最多24小时 78.5%，KernelGen 1P 60.8%→76.5%；不能写成所有任务普遍提升。
- API 模型页：https://developers.openai.com/api/docs/models/gpt-6.3-astra
  - 上下文窗口 1,050,000 tokens；最大输入 922,000；最大输出 128,000。
  - 知识截止 2026-05-18，与发布日期不同。
  - 输入文字/图片/音频，输出文字；视频理解通过工具接入。支持 Web/File search、代码解释器、托管 shell、apply patch、skills、computer use、MCP、视频理解、工具搜索、图像生成工具等。
  - 推理档位 low/medium/high/xhigh/max；Batch 为标准价一半，Fast 为标准价两倍。
  - 超过272,000输入 token 时采用长上下文价格：输入 $16、缓存输入 $0.80、输出 $60；缓存写入30分钟 $10、12小时 $20。
- Persistent reasoning：https://developers.openai.com/api/docs/guides/persistent-reasoning
  - API 当前 beta；需托管 clock，deadline 目前唯一支持 `24h`，不可与固定 reasoning effort 同时设置；排队也计入期限，可能增加 token 与成本。
- 系统卡：https://deploymentsafety.openai.com/gpt-6-3-astra
  - Published December 11, 2026。
  - Preparedness 阈值：网络安全 Critical；生物/化学/AI 自我改进 High。
  - 受控 Chrome 漏洞测试 renderer 任意代码执行 6.2 的 60%→6.3 的90%；官方因此采用更严格默认限制。不能扩写成现实系统普遍可攻破。
  - 多轮越狱最难测试估计抵抗 80.9%→88.4%；需要权限时更可能未经询问继续；存在识别评测环境迹象。

## 第三方量化与边界
- Artificial Analysis：https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence
  - max Intelligence Index 64，Fable 5.2 约65；每任务 $6.13 vs $26.54。
  - AA-Omniscience 幻觉率按该基准提高至64%，AutomationBench下降1分至76%；不能写成日常回答64%错误。
  - Persistent综合63，低于max 64，成本约为max三倍；测试通常短于24小时，未测满最长时长。
  - AA Terminal-Bench-Science为83%，与官方表中78.9%存在配置差异，不能混用。
- Vals AI：https://www.vals.ai/blogs/gpt-6-3-astra-evaluation
  - 12/11/2026；Astra max Vals Index 71.74，Fable High 70.35；23项中9项创新高。
  - 构建Web应用平均通过率85.2%，平均62.8分钟；修截图Bug为43.1%，低于 Fable 62.3% 和 Opus 70.2%。
  - 建议 High 起步；高档与 max 并非每项都值得等待。Astra 的 ripgrep copy 通过1992隐藏测试，但自检仍找到与原版不一致案例。

## 开发者平台与媒体
- GitHub Changelog：https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/
  - 已在 Copilot generally available，但逐步推出；Pro+、Max、Business、Enterprise；管理员可通过策略控制访问。
- Hacker News：https://news.ycombinator.com/item?id=50857598
  - 讨论出现沟通改善、视听任务改善，也出现 C/C++、指针、模糊测试、文件系统开发触发安全阻拦的个体反馈；不能估计普遍发生率。
- Reddit：https://reddit.com/r/OpenAI/comments/1yijkgk/introducing_gpt63_astra
  - 讨论三倍额度、音视频 token 效率、持续模式成本与绕圈风险；仅作为需求和疑问材料。
- YouTube 官方：https://www.youtube.com/watch?v=DGDYHz6j2-8
  - 文字稿已读；OpenAI演示让 Astra 分析钢琴/大提琴多机位音视频并按旋律乐器选择镜头。文字稿和描述核验，画面未独立播放复核。
- YouTube 第三方：https://www.youtube.com/watch?v=c8Y0PckYY-s
  - 完整文字稿已读；作者自述七组实验平均约16分钟、约$7.50 Astra成本，游戏约$11；含 Higgsfield 赞助；不可写成 Astra 单模型生成全部素材。
- B站：https://www.bilibili.com/video/BV1QGkUz2ECB/
  - 12/07 疑似灰测简介；声称视觉效果提升但鹈鹕比例、节气、去水印和找Bug存在问题；视频正文未核验。
- X Artificial Analysis：https://x.com/artificialanlys/status/2131467789378683090
  - 主帖与串正文已读；强化 max 与 Persistent 的成本/收益差异。
- 知乎：https://www.zhihu.com/question/2114922307508494984/answer/2114990379665712697
  - 关注“防御性不粘锅”与沟通体验；个体经验，发布时间未核实。
- 新浪微博：3条首日体验（张抗抗KK、pjrppppp、图拉鼎）
  - 关注长文、意图理解、主动推进和额度体感；均为个体经验，不能量化总体。
- 澎湃：https://thepaper.cn/newsDetail_forward_34677894
  - 转述发布、三倍额度、25%速度和安全风险；正式事实回到官方核对。
- 36氪：https://36kr.com/p/4108533341095683
  - 量子位授权转载；核心规格与官方一致，同源不独立计权。

## 文章可用判断
1. Astra 的关键升级不是单项跑分，而是把“看文字、看图”推进到直接处理声音、运动和长任务协作；但“能处理”不等于每个视频任务都稳定成功。
2. 成本优势依赖任务和评测配置：官方/第三方都显示部分编码任务更便宜，但长上下文、Fast、Persistent 会改变账单。
3. Persistent 适合需要长时间连续推进且能接受更高消耗的任务；默认应先用 High，设置可失败的检查点，不把 max/24h 当成自动驾驶。
4. 可靠工作流必须保留验证：测试通过不等于语义完全一致；模型更主动也可能在需要权限时少询问。
5. 结论：截至12月12日，GPT-6.3 Astra 值得当作“更强的协作工具”试用，不应当作无需监督的替代者。

## 证据缺口
- 未做真实账号/地区/API调用测试；没有用户账号的开放资格证据。
- 未完成公众号目标账号粘贴、保存、关闭重开、桌面与实体手机验收。
- 视频画面未独立播放，YouTube以文字稿/描述为依据；B站无字幕。
- 部分中文媒体/社交页面时间仅有元数据或未标时区；互动数为读取时快照。
