---
id: no-obsidian-edit-save
name: 无 Obsidian 编辑保存
version: 1.0.0
scope: 公共
depends_on: []
core: false
derived_from: null
base_version: null
base_updated: false
diff_summary: ""
---

# 无 Obsidian 时：编辑 skill ball、保存，再交给 conductor

## 什么时候用这份 skill

用户还没用 Obsidian，也还没开通云端 Obsidian 账号。

这种情况下，编辑、保存和后面的沉淀都不依赖 Obsidian。改动保存在 workflow-fleet 自己的文件里。

## 用到的文件

| 文件 | 作用 |
|---|---|
| `skills/` 下的 skill Markdown 文件 | 每个 skill ball 的说明正文，文件头格式见 [schema/skill文件头.md](../schema/skill文件头.md) |
| 气球清单（例如 `examples/minimal/balloons.json`） | 记录有哪些气球、谁连着谁、矛盾的 A/B 选项 |

文件位置由用户指定。conductor 不要自己选一个私人目录。

## 步骤

### 1. 编辑

1. 用户打开气球图，点开一个 skill ball 看它的说明。最小示例是 `examples/minimal/index.html`，最终形态示意是 `examples/最终形态/index.html`。两张都只给人看。
2. 内容由人来改。用户用白话说出要改哪里、改成什么。
3. conductor 把用户的话整理成改动，先念给用户确认，不自己加内容。

### 2. 保存

1. conductor 按用户确认的改动，修改这个 skill ball 对应的 skill Markdown 文件。
2. 文件头里的 `version` 升一位，例如 1.0.0 改成 1.1.0。
3. 如果气球的名字、连接或种类变了，同步更新气球清单。
4. conductor 告诉用户：改了哪个文件、从哪一版到哪一版、改了哪几句。

**现在的实际情况：** 两个页面都不能直接改字，也没有把内容写入 skill 文件的保存按钮。最小示例能点开气球、能做 A/B 选择。最终形态示意还能拖、能切换远景 / 中间层 / 近景，并有「人工修改，生成新版」和「新版仍有问题」，但这两个按钮只改页面上的演示，不改真实 skill 文件。现在的保存，是由 conductor 改 skill 的 Markdown 文件并记下新版本。不要跟用户说页面已经能保存。

### 3. 保存之后，交给 conductor 做下一步

用户对 conductor 说一句就行，例如：

```text
我刚改好并保存了一个 skill ball。请按刚保存的版本做下一步：
1. 迭代保存：把这次改动记成新版本，旧版本留着，能找回去。
2. 沉淀：把这次确认下来的做法，整理进本项目的 skill 文件和气球清单，不依赖 Obsidian。
3. 分发：按这次的内容，把任务分给该做的那台设备，其他设备不重复做同一件事。
4. 做完告诉我：新版本号、沉淀到了哪个文件、任务分给了哪台设备。
```

## 版本怎么留

- 人改完后，在这个 skill 的同一级多出一个新版。助手优先用新版。同一级最多保留旧版和新版两个。
- 旧版退出日常使用时归档，并留下一条能找回去的线索。
- 只有人指导修改时才进入版本流程。任务失败本身不生成新版本。

详见 [protocol/派发协议.md](../protocol/派发协议.md) 第 4 节。

## 遇到互相矛盾的内容

- 编辑或保存时，如果发现两套说法不一样，conductor 不自动挑一套，也不自动合并。
- 列出 A 和 B，用白话写清两套各自怎么说，并附上来源。
- 用户没选之前，两条都标「矛盾待定」。
- 用户选定后，采用的那一套进入日常使用，另一套退出日常使用，只留痕。

详见 [protocol/派发协议.md](../protocol/派发协议.md) 第 5 节。

## 不要做的事

- 不要求用户安装 Obsidian，也不要求开通云端 Obsidian 账号。
- 不编造页面上还不存在的按钮，也不编造云端账号流程。
- 不把密码、令牌、私人路径写进 skill 文件或气球清单。
