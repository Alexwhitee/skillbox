# 查找、下载和运行

## 搜索与判定

先写出缺失能力，再按“输入/输出 + 核心功能 + 平台/框架”用中英文关键词搜索。GitHub CLI 可用时检查 `gh search repos --help` 后搜索；否则用现有联网工具，不强制安装搜索 CLI。需要 skill 时查询相关技能仓库，但 skill 和可运行项目是两种资源，不能把找到 SKILL.md 等同于已有处理引擎。

对最有希望的少数候选读官方 README、安装说明、LICENSE、依赖/模型说明和相关入口；必要时核对更新、归档状态及 issues 中与任务直接相关的问题。满足需求且兼容本机的工具优先；不是要求最新、星最多或承诺全自动。没有明确许可的仓库不标“开源可商用”。

记录最低充分证据：路径/URL、具体覆盖的环节、输入输出、运行入口、硬件和服务要求、许可/费用、未验证项。遇到 CUDA-only、未授权云端或不满足内存的方案时不假装本地可用；换一个实际可行方案或报告真实阻塞。

## 下载约定

1. 先在 `/Users/xi/dev2/agent-skills/GitHub-xiangmu/` 的 `PROJECT_INDEX.md` 和现有分类目录里按来源查重。GitHub 源码比较仓库的 `owner/repo`，忽略 URL 协议、大小写和 `.git` 后缀。Release 另核对版本、平台和架构。已有匹配目录时优先复用，保留本地改动。
2. 按 `PROJECT_INDEX.md` 的分类说明选目录。缺少索引时沿用磁盘上已有的分类，完成下载后建立索引和对应分类。新项目按主要用途选一个位置，无法归类时用 `other/`。每个工具放在独立的 `<分类>/<repo>/`，异源同名时用 `<分类>/<owner>--<repo>/`，目标已占用时核对归属并选用空闲路径。Release 多版本确需并存时，可在项目目录下按版本存放。
3. 从核对过的 GitHub 仓库或官方 Release 下载。源码默认用 HTTPS clone URL。Release 按本机平台和架构选附件，发布方提供校验值时进行核对。验证 Git 工作树或下载文件完整后，在对应分类表中新增或更新一行，记录相对目录、用途、GitHub 仓库或 Release 版本链接。同一项目只保留一行，使用已有记录更新。失败的下载不登记为可用的本地项目。实际运行是否成功另记在任务交付里。

下面以设计类仓库为例。先完成查重，用核对过的仓库 URL 和空闲目标路径替换示例值。

```bash
project_library='/Users/xi/dev2/agent-skills/GitHub-xiangmu'
mkdir -p "$project_library/design"
git clone --depth 1 -- 'https://github.com/owner/repo.git' "$project_library/design/repo"
```

把仓库 URL 和目标作为命令参数传入，凭据通过现有认证工具提供。已有仓库先查看 remote、状态和版本，确需更新时保留本地改动。下载 submodule、LFS 或模型前核对规模和必要性。

Git clone 本身不是安装，也不是验收。检查仓库内安装脚本、依赖和可执行入口后再运行。保持 `.venv`、项目本地包或该工具现有环境隔离，不擅自 `sudo`、升级全局 Python/Node、关闭系统保护或重配所有服务。不用 `curl | sh` 跳过检查。

## 从最小运行到真实产物

按所选工具的实际文档检查环境，先读取 `--help` 或运行小样；项目提供离线/无需模型的验证时优先。缺凭据只检查是否配置，不打印值；请求通过环境或工具设置配置，不让用户把 token 粘进对话。用户授权过的服务可沿用，不能失败后自动换成收费服务。

最小小样必须覆盖最可能失败的关键能力，如渲染、导入、识别或导出，而非只 `--version`。通过后处理真实输入，尽量保留原始资料与编辑工程。输出目录、依赖环境与工具库用途分明，不在软件源码里覆盖内置 demo 充当用户工程。

验收按需求：检查可打开、内容正确、格式与关键参数、可复现入口。连续同类失败在一次有依据修复后仍未解决，保留日志摘要与产物并报告阻塞，不反复重装、下载不同大模型或无限换项目。可完成的独立部分继续。

## 参考了哪些相近 skill

这是自编的任务路由与执行流程，参考以下公开思路，不复制第三方实现、不要求安装它们，也不采用它们的子代理调度或 stars 硬阈值：

- [vercel-labs/skills 的 find-skills](https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md)：发现已有技能、围绕能力检索，适合补充 skill 发现环节；本身不是本地项目执行器。
- [everything-claude-code 的 search-first](https://github.com/affaan-m/everything-claude-code/blob/main/skills/search-first/SKILL.md)：先查现成方案，再决定直接采用、少量适配或实现；本 skill 加入用户指定本地库、下载位置与真实产物验收。
