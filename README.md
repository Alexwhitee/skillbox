# Skillbox 使用场景索引

从手头的任务查找技能。技能名称取自各文件的 `SKILL.md`，例如目录 `Humanizer-zh-main` 对应的技能名是 `humanizer-zh`。每个独立技能归入一个主场景，套件子技能跟随套件入口。

## 场景目录

| 场景 | 文件夹 | 入口 |
| --- | --- | ---: |
| [通用](#通用) | [`common`](skills/common/) | 4 个独立技能 |
| [应用开发与集成](#应用开发与集成) | [`application-development`](skills/application-development/) | 11 个独立技能 |
| [工程协作与验收](#工程协作与验收) | [`engineering-workflow`](skills/engineering-workflow/) | 11 个独立技能 |
| [部署与安全运维](#部署与安全运维) | [`deployment-and-security`](skills/deployment-and-security/) | 9 个独立技能 |
| [模型渠道与成本](#模型渠道与成本) | [`model-operations`](skills/model-operations/) | 4 个独立技能 |
| [检索与数据处理](#检索与数据处理) | [`search-and-data`](skills/search-and-data/) | 2 个独立技能 |
| [写作与办公文档](#写作与办公文档) | [`writing-and-documents`](skills/writing-and-documents/) | 14 个独立技能 |
| [笔记与知识库](#笔记与知识库) | [`knowledge-management`](skills/knowledge-management/) | 5 个独立技能 |
| [图像音频与视频](#图像音频与视频) | [`media-production`](skills/media-production/) | 12 个独立技能 |
| [自媒体内容创作](#自媒体内容创作) | [`content-creation`](skills/content-creation/) | 13 个独立技能 |
| [求职采购与娱乐](#求职采购与娱乐) | [`personal`](skills/personal/) | 5 个独立技能、1 个独立仓库 |
| [游戏开发](#游戏开发) | [`game-development`](skills/game-development/) | 1 个套件，共 80 份技能文件 |

主仓库有 90 个独立技能、6 个 Hyper-Extract 子技能、1 份视频套件内的 Manim 副本和 1 份口播成片内的 SVG 动效子技能。游戏开发套件和塔罗是本机的独立 Git 仓库，共有 81 份技能文件。它们的链接指向各自的本地仓库。

2026-12-03 从本机的 `codex-skill-library` 迁入 33 个技能，笔记与知识库、自媒体内容创作是为它们新增的两个场景。迁入的 6 个上游仓库快照不带 `.git`。

## 通用

各类项目按需选用。先找可复用的本地工具，缺资料时再选检索入口，交付前核验关键检查。

| 要做的事 | 技能 |
| --- | --- |
| 查本地技能和项目，复用适合的工具 | [tool-first](skills/common/tool-first/SKILL.md) |
| 查公开网页、文档和资料 | [sxng](skills/common/sxng/SKILL.md) |
| 查指定平台的内容，例如社交媒体、视频、播客或 RSS | [agent-reach](skills/common/agent-reach/SKILL.md) |
| 验证测试或 CI 门禁确实能抓住它声称覆盖的问题 | [false-green](skills/common/false-green/SKILL.md) |

三个迁移入口的旧路径是指向 `common` 的相对符号链接，供 Skill Manager 按原来源路径检查更新。

## 原目录的分类判断

| 原目录 | 独立入口 | 分类判断 |
| --- | ---: | --- |
| `imported/development` | 26 | 作为工程领域的总类可用，找具体任务时跨度过大。API 开发、处理 PR、上线和安全审查走不同入口。 |
| `imported/general-tools` | 5 | 分类边界最弱。网页检索、工具选型、结构化抽取、商品查询和求职各有明确的使用场景。 |
| `imported/media-and-documents` | 13 | 文档和视听内容都可能是交付物，但选择技能时，PPT 复原、Excel 仪表盘和视频剪辑是三条不同的工作流。 |
| `imported/model-operations` | 4 | 主题集中。按新采集用量、查询已有报表、排查上游渠道和优化调用成本区分即可。 |
| `imported/research-projects` | 5 | 主题集中。选题、开题、实验记录和专利交底都有明确归属。Jupyter 的主场景在本库是实验和探索，也可用于一般数据分析。 |
| 仓库根目录 | 8 | 根目录的技能没有统一场景入口。工作树、代理协作、验收和改动说明应与 PR 和发布工具一起查找，日报、润色和 Markdown 图表归入写作。 |

## 应用开发与集成

| 要做的事 | 技能 |
| --- | --- |
| 设计 REST API 的资源、错误响应、分页和版本策略 | [api-design](skills/application-development/api-design/SKILL.md) |
| 开发或升级 ASP.NET Core Web 应用和服务 | [aspnet-core](skills/application-development/aspnet-core/SKILL.md) |
| 编写或优化 React 和 Next.js 的组件、数据加载与打包 | [react-best-practices](skills/application-development/react-best-practices/SKILL.md) |
| 开发或排查 WinUI 3 桌面应用 | [winui-app](skills/application-development/winui-app/SKILL.md) |
| 获取 Figma 节点、设计上下文、截图或资源，排查 Figma MCP | [figma](skills/application-development/figma/SKILL.md) |
| 把指定 Figma 节点实现成项目代码，并对照原稿检查 | [figma-implement-design](skills/application-development/figma-implement-design/SKILL.md) |
| 做项目官网、产品展示页或双语使用手册 | [project-site](skills/application-development/project-site/SKILL.md) |
| 查询 OpenAI 产品和 API 的官方接入文档 | [openai-docs](skills/application-development/openai-docs/SKILL.md) |
| 开发 ChatGPT Apps SDK 应用，连接 MCP 服务与界面 | [chatgpt-apps](skills/application-development/chatgpt-apps/SKILL.md) |
| 开发连接外部工具或服务的 MCP Server | [mcp-builder](skills/application-development/mcp-builder/SKILL.md) |
| 用 HTML 做高保真原型、幻灯片、动画或信息图，并评审设计 | [huashu-design](skills/application-development/huashu-design-studio/SKILL.md) |

## 工程协作与验收

| 要做的事 | 技能 |
| --- | --- |
| 用 Git worktree 并行推进几个改动，再合回主线 | [concurrent-worktrees](skills/engineering-workflow/concurrent-worktrees/SKILL.md) |
| 拆分代理任务、写清交接约束并核验回传结果 | [delegating-to-agents](skills/engineering-workflow/delegating-to-agents/SKILL.md) |
| 管理 Linear 工单和项目状态 | [linear](skills/engineering-workflow/linear/SKILL.md) |
| 逐条处理 GitHub PR 的审查意见 | [gh-address-comments](skills/engineering-workflow/gh-address-comments/SKILL.md) |
| 排查 GitHub Actions 上失败的 PR 检查 | [gh-fix-ci](skills/engineering-workflow/gh-fix-ci/SKILL.md) |
| 按请求一次完成暂存、提交、推送和开 PR | [yeet](skills/engineering-workflow/yeet/SKILL.md) |
| 用浏览器 CLI 跑页面流程、填表、截取页面快照或提取页面数据 | [playwright](skills/engineering-workflow/playwright/SKILL.md) |
| 保持浏览器或 Electron 会话，反复调试和检查 UI | [playwright-interactive](skills/engineering-workflow/playwright-interactive/SKILL.md) |
| 在交接、发布或验收前集中关闭遗留问题，做整批审查 | [batch-closeout](skills/engineering-workflow/batch-closeout/SKILL.md) |
| 从提交历史整理面向用户的版本说明 | [changelog-generator](skills/engineering-workflow/changelog-generator/SKILL.md) |
| 同时编写给开发者的改动说明和给主管的工作汇报 | [commit-report](skills/engineering-workflow/commit-report/SKILL.md) |

## 部署与安全运维

| 要做的事 | 技能 |
| --- | --- |
| 用 Docker 和 Compose 配置容器、网络、卷和开发环境 | [docker-patterns](skills/deployment-and-security/docker-patterns/SKILL.md) |
| 规划数据库结构或数据迁移，处理回滚和停机风险 | [database-migrations](skills/deployment-and-security/database-migrations/SKILL.md) |
| 把网站或应用发布到指定托管平台 | [vercel-deploy](skills/deployment-and-security/vercel-deploy/SKILL.md)、[netlify-deploy](skills/deployment-and-security/netlify-deploy/SKILL.md)、[render-deploy](skills/deployment-and-security/render-deploy/SKILL.md) |
| 查看 Sentry 事件、生产错误和健康状态 | [sentry](skills/deployment-and-security/sentry/SKILL.md) |
| 对受支持语言和框架做代码安全审查 | [security-best-practices](skills/deployment-and-security/security-best-practices/SKILL.md) |
| 从 Git 历史找敏感代码的维护责任和人员集中风险 | [security-ownership-map](skills/deployment-and-security/security-ownership-map/SKILL.md) |
| 从仓库梳理资产、信任边界和缓解措施 | [security-threat-model](skills/deployment-and-security/security-threat-model/SKILL.md) |

## 模型渠道与成本

| 要做的事 | 技能 |
| --- | --- |
| 检查 Claude 或 Gemini 的中转渠道可用性及行为差异 | [channel-probe](skills/model-operations/channel-probe/SKILL.md) |
| 从 Aimass 或 NewAPI 网站拉取用量日志，并跟踪采集和导出 | [chen-datapaqu](skills/model-operations/chen-datapaqu/SKILL.md) |
| 按项目、用户和时间查询已经同步的 NewAPI 用量报表 | [chen-wufuqi](skills/model-operations/chen-wufuqi/SKILL.md) |
| 设计 LLM 调用的模型路由、预算、重试和缓存策略 | [cost-aware-llm-pipeline](skills/model-operations/cost-aware-llm-pipeline/SKILL.md) |

## 检索与数据处理

| 要做的事 | 技能 |
| --- | --- |
| 设计结构化抽取的 YAML 模板、记录和知识图谱 | [hyper-extract](skills/search-and-data/hyper-extract/SKILL.md) |
| 从 CSV 或表格数据制作带 KPI、图表和趋势的 Excel 看板 | [officecli-data-dashboard](skills/search-and-data/officecli-data-dashboard/SKILL.md) |

Hyper-Extract 子技能按工作顺序查找。选择抽取类型用 [brainstorm](skills/search-and-data/hyper-extract/brainstorm/SKILL.md)，设计记录或关系图谱用 [record-designer](skills/search-and-data/hyper-extract/record-designer/SKILL.md) 或 [graph-designer](skills/search-and-data/hyper-extract/graph-designer/SKILL.md)，检查语法和结构用 [yaml-validator](skills/search-and-data/hyper-extract/yaml-validator/SKILL.md)，优化现有模板用 [template-optimizer](skills/search-and-data/hyper-extract/template-optimizer/SKILL.md)，补充多语言用 [multilingual](skills/search-and-data/hyper-extract/multilingual/SKILL.md)。

## 写作与办公文档

| 要做的事 | 技能 |
| --- | --- |
| 润色已有中文文章、评论和文档，保留事实和作者语气 | [humanizer-zh](skills/writing-and-documents/Humanizer-zh-main/SKILL.md) |
| 从当天的零散记录整理实习日报 | [intern-daily-report](skills/writing-and-documents/intern-daily-report/SKILL.md) |
| 让 Markdown 图表在旧编辑器或内网 Wiki 里正常渲染 | [md-diagram-safe](skills/writing-and-documents/md-diagram-safe/SKILL.md) |
| 读取、制作或检查有版式要求的 PDF | [pdf](skills/writing-and-documents/pdf/SKILL.md) |
| 把图片、截图或扫描件还原为对象级可编辑的 PPT | [nature-image2ppt](skills/writing-and-documents/nature-image2ppt/SKILL.md) |
| 给 PPT 增加跨页对象连续运动的 Morph 转场 | [morph-ppt](skills/writing-and-documents/morph-ppt/SKILL.md) |
| 将从 HTML 导出的 PPT 与原稿对照，修复布局和内容偏差 | [pptx-html-fidelity-audit](skills/writing-and-documents/pptx-html-fidelity-audit/SKILL.md) |
| 把纯文本或粗糙的 Markdown 整理成带 frontmatter 的规范文章 | [baoyu-format-markdown](skills/writing-and-documents/baoyu-format-markdown/SKILL.md) |
| 按清单清理中文里的 AI 腔，例如段末总结、对比句式和黑话 | [deslop-zh](skills/writing-and-documents/deslop-zh/SKILL.md) |
| 按场景和力度改写中英文文本，或只标注问题不改写 | [shuorenhua](skills/writing-and-documents/shuorenhua/SKILL.md) |
| 把 Markdown 排成苹果风格的 PDF 白皮书 | [huashu-md-to-pdf](skills/writing-and-documents/huashu-md-to-pdf/SKILL.md) |
| 从素材做到成品 PPTX，含 AI 插画和 18 种设计风格 | [huashu-slides](skills/writing-and-documents/huashu-slides/SKILL.md) |
| 准备演讲或分享，检查大纲、开场和幻灯片讲法 | [huashu-speech-coach](skills/writing-and-documents/huashu-speech-coach/SKILL.md) |
| 读懂 PDF、Word、PPTX、Excel、图片或压缩包，产出带出处的理解笔记 | [light-file-reading](skills/writing-and-documents/light-file-reading/SKILL.md) |

`humanizer-zh`、`deslop-zh` 和 `shuorenhua` 都做去 AI 味：第一个润色已有文章并保留作者语气，第二个按清单清理中文，第三个按场景控制改写力度。

`morph-ppt` 和 `officecli-data-dashboard` 分别引用 `officecli-pptx` 和 `officecli-xlsx` 的基础规则。本仓库记录了这两个场景技能，基础规则对应的技能目录需在使用环境中另行提供。

## 笔记与知识库

Obsidian 和 Notion 的笔记操作。写笔记内容、建数据库视图、批量读写和白板文件各有入口。

| 要做的事 | 技能 |
| --- | --- |
| 写 Obsidian 笔记，用双链、嵌入、标注块和属性 | [obsidian-markdown](skills/knowledge-management/obsidian-markdown/SKILL.md) |
| 给笔记建表格、卡片或列表视图，带筛选、公式和汇总 | [obsidian-bases](skills/knowledge-management/obsidian-bases/SKILL.md) |
| 用命令行读写 Obsidian 库，或调试插件和主题 | [obsidian-cli](skills/knowledge-management/obsidian-cli/SKILL.md) |
| 创建或修改 Obsidian 的白板文件 | [json-canvas](skills/knowledge-management/json-canvas/SKILL.md) |
| 用 `ntn` 读写 Notion 页面、上传文件或部署 Worker | [notion-cli](skills/knowledge-management/notion-cli/SKILL.md) |

## 图像音频与视频

| 要做的事 | 技能 |
| --- | --- |
| 生成或编辑图片、抠图和换背景 | [imagegen](skills/media-production/imagegen/SKILL.md) |
| 截取系统桌面、窗口或屏幕区域 | [screenshot](skills/media-production/screenshot/SKILL.md) |
| 把文字变成语音或旁白 | [speech](skills/media-production/speech/SKILL.md) |
| 把录音或视频变成文字，按需区分说话人 | [transcribe](skills/media-production/transcribe/SKILL.md) |
| 对现有素材剪辑、调色、加字幕或叠加动画 | [video-use](skills/media-production/video-use/SKILL.md) |
| 用 HTML 创作视频画面、转场、片头和动态字幕 | [hyperframes](skills/media-production/hyperframes/SKILL.md) |
| 初始化、检查、预览或渲染 HyperFrames 项目 | [hyperframes-cli](skills/media-production/hyperframes-cli/SKILL.md) |
| 制作数学推导、算法或技术概念的程序化动画 | [manim-video](skills/media-production/manim-video/SKILL.md) |
| 下载视频、音频、字幕，或把内容提取成分段的文字稿 | [video-transcript-downloader](skills/media-production/video-transcript-downloader/SKILL.md) |
| 抓取网站的品牌和素材，做成产品宣传片或产品演示 | [website-to-hyperframes](skills/media-production/website-to-hyperframes/SKILL.md) |
| 安装 HyperFrames 注册表里的 block 和 component，并接入合成 | [hyperframes-registry](skills/media-production/hyperframes-registry/SKILL.md) |
| 查在 HyperFrames 合成里写 GSAP 动画的写法 | [gsap](skills/media-production/gsap/SKILL.md) |

`website-to-hyperframes`、`hyperframes-registry` 和 `gsap` 是 HyperFrames 的配套技能，和上表的 `hyperframes`、`hyperframes-cli` 一起用。

`video-use` 的 Manim 工作流直接引用同包的 [manim-video 副本](skills/media-production/video-use/skills/manim-video/SKILL.md)。两份内容相同，独立使用时从上表进入。

## 自媒体内容创作

面向发布到公众号、小红书、抖音和视频号的内容，从选题、写稿、配图、排版到发布前的检查。通用的生图、配音和视频渲染工具在图像音频与视频里找。

| 要做的事 | 技能 |
| --- | --- |
| 拆解对标抖音视频，写种草或千川投放脚本 | [huashu-douyin-script](skills/content-creation/huashu-douyin-script/SKILL.md) |
| 把主题和素材做成小红书图文卡片或短视频脚本 | [xhs-writer](skills/content-creation/xhs-writer-skill/SKILL.md) |
| 做小红书封面和配图 | [huashu-xhs-image](skills/content-creation/huashu-xhs-image/SKILL.md) |
| 把文章排成能直接粘贴到公众号的 HTML | [gzh-design](skills/content-creation/gzh-design/SKILL.md) |
| 做公众号封面、正文插图或信息图 | [huashu-wechat-image](skills/content-creation/huashu-wechat-image/SKILL.md) |
| 检查视频标题、封面和开头承接 | [huashu-video-check](skills/content-creation/huashu-video-check/SKILL.md) |
| 发布前审查视频、图文或带货内容的平台违规风险 | [self-media-compliance-review](skills/content-creation/self-media-compliance-review/SKILL.md) |
| 诊断个人 IP 账号，规划定位、内容和变现 | [ip-entrepreneur](skills/content-creation/ip-entrepreneur-skills/SKILL.md) |
| 剪掉口播里的口误和静音，并校对字幕 | [剪口播](skills/content-creation/剪口播/SKILL.md) |
| 把剪好的口播配上素材和动画，合成成片 | [口播成片](skills/content-creation/口播成片/SKILL.md) |
| 把剪视频时纠正的问题写回规则文档 | [自进化](skills/content-creation/自进化/SKILL.md) |
| 用可复用的配方生产 AI 短视频，支持单镜头返工 | [capsule-cinema](skills/content-creation/capsule-cinema/skills/capsule-cinema/SKILL.md) |
| 把一本书或长视频蒸馏成一组可调用的技能 | [cangjie-skill](skills/content-creation/cangjie-skill/SKILL.md) |

`口播成片` 内含子技能 [ian-xiaohei-svg-motion](skills/content-creation/口播成片/动画/ian-xiaohei-svg-motion/SKILL.md)，做小黑漫画风格的 SVG 解释动画。`capsule-cinema` 是上游仓库的完整目录，入口在 `skills/capsule-cinema/`，运行时脚本在同级的 `scripts/` 和 `lib/`。

## 求职采购与娱乐

| 要做的事 | 技能 |
| --- | --- |
| 根据职位描述调整简历中的经历、技能和成果 | [tailored-resume-generator](skills/personal/tailored-resume-generator/SKILL.md) |
| 查询国内电商商品、供应商和比价 | [cn-ecommerce-search](skills/personal/cn-ecommerce-search/SKILL.md) |
| 配置和运行本地的 Horosa 占星 MCP 服务 | [horosa-skill](skills/personal/horosa-skill/SKILL.md) |
| 给 Codex 制作或修复动画宠物的精灵图集 | [hatch-pet](skills/personal/hatch-pet/SKILL.md) |
| 用提问引导重新推导一个代码库的设计，准备面试讲解 | [rederive](skills/personal/rederive/skills/rederive/SKILL.md) |
| 抽塔罗牌并解读牌阵，本机独立仓库 | [tarot](skills/personal/tarot-skill/SKILL.md) |

`rederive` 是上游仓库的完整目录，入口在 `skills/rederive/`。

## 游戏开发

`awesome-gamedev-agent-skills` 提供 79 个游戏开发技能和 1 个路由入口。已知引擎时按引擎找实现方法，跨引擎问题按专项找，玩法原型按游戏类型找，参赛或上架按流程找。

| 要做的事 | 入口 |
| --- | --- |
| 按项目引擎和当前任务选择技能 | [router](skills/game-development/awesome-gamedev-agent-skills/router/SKILL.md) |
| 找到任一游戏技能并查看用途 | [技能完整索引](skills/game-development/awesome-gamedev-agent-skills/README.md#catalog) |
| 在特定引擎中实现或排查功能，共 50 个 | [Godot](skills/game-development/awesome-gamedev-agent-skills/skills/godot/)、[Unity](skills/game-development/awesome-gamedev-agent-skills/skills/unity/)、[Unreal](skills/game-development/awesome-gamedev-agent-skills/skills/unreal/)、[Ebitengine](skills/game-development/awesome-gamedev-agent-skills/skills/ebitengine/)、[Web 引擎](skills/game-development/awesome-gamedev-agent-skills/skills/web-engines/)、[其他引擎](skills/game-development/awesome-gamedev-agent-skills/skills/other-engines/) |
| 解决 AI、物理、音频、渲染、镜头和性能等专项问题，共 15 个 | [开发专项](skills/game-development/awesome-gamedev-agent-skills/skills/disciplines/) |
| 设计平台跳跃、RPG、塔防等类型的游戏，共 9 个 | [游戏类型](skills/game-development/awesome-gamedev-agent-skills/skills/genres/) |
| 做快速原型、参加 Game Jam、写设计文档或发布，共 5 个 | [开发与发布流程](skills/game-development/awesome-gamedev-agent-skills/skills/workflows/) |
