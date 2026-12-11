# workflow-fleet

**给完全不懂代码的人用的跨设备工作流管理工具。** 一句话交给 conductor（调度入口），它就把你几台电脑上的 skill 和工作流收到一起，摆成一张气球图，让你一眼看全。

> **关于叫法：** skill 是当前阶段的叫法。未来 skill 可能嵌入模型，这个词可能会淡出。本项目的定位是跨设备工作流管理，气球图只是界面上的展现形式。

> **许可证：** MIT。地址是 [aoxi0227-bit/workflow-fleet](https://github.com/aoxi0227-bit/workflow-fleet)。

## 气球图

下面三张图是最终形态示意页的截图。打开仓库就能先看到气球长什么样。自己点，用浏览器直接打开 [`examples/最终形态/index.html`](examples/最终形态/index.html)，不用装别的东西。怎么打开、页面能演示到哪一步，见 [使用](#使用)。

![近景气球图：气球和连线全部展开](docs/示意图/近景气球图.png)

![远景星团图：需求大类收成星团](docs/示意图/远景星团图.png)

![并行点亮图：ICCS 查询、iCargo 订舱、邮件收数三条路径同时点亮](docs/示意图/并行点亮图.png)

## 目录

- [气球图](#气球图)
- [它解决什么](#它解决什么)
- [安装 / 部署](#安装--部署)
- [使用](#使用)
- [没有 Obsidian 时怎么改、怎么保存](#没有-obsidian-时怎么改怎么保存)
- [依赖](#依赖)
- [仓库目录](#仓库目录)
- [感谢](#感谢)
- [延伸阅读](#延伸阅读)

## 它解决什么

你可能在好几台电脑上各自让 AI 助手干活。每台电脑上都有一份份 skill，就是教助手怎么做事的说明。电脑一多、skill 一多，同一件事可能被重复做几遍，几份说明的说法还可能互相打架。

workflow-fleet 把所有电脑上的 skill 和定期要跑的任务收到一张清单里：

- 重复的去掉；
- 说法打架的，列出 A 和 B，由你选一套，助手不替你挑；
- 之后由 conductor 按需要，把任务分给该做的那台电脑。

你不用写代码，也不用打开代码文件夹，说出你要办的事就行。

## 安装 / 部署

你不用自己敲命令。复制下面整段话，发给 conductor，让它来部署。

```text
请帮我部署 workflow-fleet（仓库：https://github.com/aoxi0227-bit/workflow-fleet）。

1. 取得这个仓库的内容，放到我指定的位置。放哪里由我告诉你，不要自己选一个私人目录。
2. 安装并对接这些相关开源项目：
   - Tailscale：跨设备连接的前提，把我的几台电脑放进同一个虚拟网络。如果某台电脑不能用 Tailscale，改用 SSH 作为替代路径。
   - ACP（Agent Client Protocol）：让各个 agent 接进来。目前实测能用的是 Minimax Code ACP 和 Kimi Code ACP。
   - Grouper：作为多设备连接和跨设备派活的技术基础。
3. 对接好以后，开始审查我所有设备上的 skill 和工作流：汇总成一张清单，去掉重复的；说法互相矛盾的，列出 A 和 B 给我选，不要替我挑。
4. 你自己把审查结果组建成本项目的 skill ball（气球清单和对应的 skill 文件），打开气球图，让我直观看到自己的 skill。
5. 做完告诉我：哪些设备已经连上，哪些没连上、原因是什么。登录或授权需要我本人操作时，停下来问我。不要把密码、令牌写进项目文件。
```

部署完成后，用浏览器直接打开下面两个文件就行，不用装别的东西。

- [`examples/最终形态/index.html`](examples/最终形态/index.html)：最终形态示意。能拖、能在远景、中间层、近景之间切换，也能点「人工修改，生成新版」和「新版仍有问题」。这两个按钮只改页面上的演示，不改真实 skill 文件。
- [`examples/minimal/index.html`](examples/minimal/index.html)：最小示例。能点开气球、做 A/B 选择、点亮并行路径。不能拖，不能切换远景、中间层、近景，也没有上面那两个按钮。

## 使用

### 气球图怎么看

| 看到的 | 意思 |
|---|---|
| 蓝色气球 | 需求大类，在最上面一层，比如订舱、查询 |
| 橙色气球 | 特异 skill，挂在某个需求大类下面，只服务这一类事 |
| 公共 skill | 好多件事都能用的做法，比如打开浏览器 |
| 黄色气球 | 派生 skill，把一个公共 skill 拖进一个特异 skill 后新长出来的 |
| 实心边框 +「核心」角标 | 核心 skill，常用到已经定下来的那个 |
| 普通线 | 一般的从属关系 |
| 加粗线 | 已经定下来的连接，像焊住了一样 |

远处看，是一团团需求；放大后，才看得到里面的气球和线。这一段切换只在最终形态示意页里。最小示例是一张固定的图，不能拉远、也不能切到中间层。

### 日常操作

两张页面都只给人看。页面上的拖动和按钮不会改仓库里的 skill 文件。要保存，是你用白话说出改哪里，conductor 按你确认的内容去改 skill 的 Markdown。

**最终形态示意** [`examples/最终形态/index.html`](examples/最终形态/index.html) 能演示这些：

1. **拖通用 skill。** 把左侧一个通用 skill（首页表格里的公共 skill）拖到某个特异 skill 上，页面上会多出一个派生的特异 skill。只出现在这张示意页上，不写入真实文件。
2. **点开看说明。** 点一个气球，侧栏显示阅读路径和说明。这些字不能在页面上改。
3. **远景、中间层、近景。** 可以切这三层，也可以滚动缩放。远处是需求大类收成的星团，拉近才展开气球和连线。中间层会把更深的新枝、派生和版本收起来。
4. **黄色和 diff 摘要。** 派生时所依据的通用 skill 后来更新了，派生出来的气球会标黄，旁边挂一段差异摘要（diff，就是「新旧差在哪」）。点开可以看，不会自动把新内容盖进去。
5. **「人工修改，生成新版」只是演示。** 点下去会在同一级多出一个新气球，并标着助手优先用新版。同一级最多留旧版和新版两个。不改真实 skill 文件。
6. **「新版仍有问题」只是演示。** 点下去会把旧版归档，留下一条能找回去的线索，再用当前内容放回原来的位置。也不改真实 skill 文件。
7. **并行需求点亮。** 可以同时点亮几条路径。

**最小示例** [`examples/minimal/index.html`](examples/minimal/index.html) 做得到的是：点开气球看说明、做 A/B 选择、点亮并行路径、点开已有的 diff 摘要。它不能拖，不能在远景、中间层、近景之间切换，也没有「人工修改，生成新版」和「新版仍有问题」。

**保存不在页面上。** 人说出要改的地方，conductor 先念给你确认，再修改对应的 skill Markdown，需要时更新气球清单。不要把示意页上新出现的气球当成已经保存的真实 skill。

### 第一次使用，遇到互相矛盾的 skill

conductor 发现两套 skill 对同一件事说法不一样时，不会自己挑一套。它列出 A 和 B，用白话写清两套各自怎么说。你选一套采用，另一套退出日常使用，只留个记录。

## 没有 Obsidian 时怎么改、怎么保存

如果你还没用 Obsidian，也还没开通云端 Obsidian 账号，照样能用。这一步不依赖 Obsidian。

流程是：

1. 在气球图里点开一个 skill ball，看它的说明。页面上不能改字。要改时，用白话告诉 conductor。
2. 保存由 conductor 完成。它按你确认的改动，修改本项目自己的 skill Markdown，需要时同步气球清单。
3. 保存后，让 conductor 做下一步：迭代保存、沉淀，再把任务分发到该做的设备。

具体做法写成了一个单独的 skill：[skills/无-obsidian-编辑保存.md](skills/无-obsidian-编辑保存.md)。

**现在的实际情况：** 两张气球图都只给人看，都不能把改动存进 skill 文件。最终形态示意页上的「人工修改，生成新版」和「新版仍有问题」只改页面演示。最小示例连这两个按钮都没有。现在的保存，是由 conductor 改 skill 的 Markdown 文件并记下新版本。

## 依赖

跨设备运行需要下面两样前提，外加一个技术基础：

- **Tailscale**：跨设备连接的前提，让几台电脑处在同一个虚拟网络里，conductor 才能统一调度。**SSH 是替代路径**：不用 Tailscale 时，可以用 SSH 从一台电脑连到另一台。
- **ACP（Agent Client Protocol）**：让各个 agent 接进来的一种约定。目前实测能用的，是 Minimax Code 的 ACP 和 Kimi Code 的 ACP。
- **Grouper**：多设备连接和跨设备派活的技术基础。

## 仓库目录

```text
AGENT.md                          agent 开工前读的入口
README.md                         给人看的首页（本文件）
skills/无-obsidian-编辑保存.md     单独 skill：没有 Obsidian 时，编辑 skill ball、保存、交给 conductor
schema/skill文件头.md              skill markdown 的文件头
schema/气球清单.schema.json        气球清单的数据格式
protocol/派发协议.md               conductor 派发协议：失败重试 2 次共 3 次，以及第一次使用的 A/B 矛盾选项
examples/minimal/                  最小示例：index.html、3 个 skill、balloons.json
examples/最终形态/index.html       最终形态示意页：可拖、可切换远景/中间层/近景；两个改版按钮只演示
examples/registry.example.json     能力清单的脱敏示例。没有 Obsidian 时，从这里看清单长什么样
docs/示意图/                       近景气球图、远景星团图、并行点亮图（最终形态页的截图）
docs/白话说明.md                   更短的白话介绍
prompts/一句话-教Agent做可视化.md   交给 agent 的一句话：可视化只给人看，开工仍读能力清单
docs/可视化.md                     气球图要满足的要求
docs/框架.md                       调度、skill 分类、版本规则
docs/GitHub入门书单.md             开这个项目可以看的 5 本书
docs/X推广写法.md                  在 X 上介绍这个项目的写法
```

## 不放进这个仓库的内容

- 密码、令牌、密钥
- 私人生活、健康、个人财务
- 客户联系方式
- 本机绝对路径里的个人目录

## 感谢

- [Tailscale](https://github.com/tailscale/tailscale)：把多台电脑放进同一个虚拟网络。许可证 BSD-3-Clause。
- [Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol)：各个 agent 通过 ACP 接入。许可证 Apache-2.0。
- [MiniMax Code CLI](https://github.com/MiniMax-AI/minimax-code)：目前实测能用的 ACP 接入之一。许可证 MIT。
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code)：目前实测能用的 ACP 接入之一。许可证 MIT。
- [Grouper](https://github.com/BlacklionXYZ2/Grouper)：多设备连接和跨设备派活的技术基础。许可证 MIT。

## 延伸阅读

想了解 GitHub 和开源，见 [docs/GitHub入门书单.md](docs/GitHub入门书单.md)。

## 许可证

本项目使用 [MIT 许可证](LICENSE)。
