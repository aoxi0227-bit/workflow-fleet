# Skill 文件头声明（草案）

每个 skill 是一份 Markdown。文件最上方用一对 `---` 包住声明。Agent 先读这段声明，再决定要不要打开正文。

```yaml
---
id: booking-entry
name: 订舱入口
version: 1.0.0
scope: 特异          # 只能是：公共 或 特异
depends_on:          # 依赖的其他 skill id，没有就写 []
  - browser
core: true           # 是否已固化为核心 skill
derived_from: null   # 若由某个公共 skill 拖入后派生，写那个公共 skill 的 id
base_version: null   # 派生时所依据的公共 skill 版本
base_updated: false  # 基准公共 skill 是否已更新、派生版尚未跟上
diff_summary: ""     # 基准更新后的差异摘要，给人点开看
---
```

## 字段

| 字段 | 必填 | 说明 |
|---|---|---|
| id | 是 | 稳定编号，不随中文名改动 |
| name | 是 | 中文简称，例如「订舱入口」 |
| version | 是 | 版本号，形如 1.0.0 |
| scope | 是 | `公共` 或 `特异`。公共是多件事都能用的；特异是某一类需求专用的 |
| depends_on | 是 | 依赖列表，元素是 skill id |
| core | 否 | `true` 表示已固化为核心。固化后尺寸回到正常大小 |
| derived_from | 否 | 派生来源的公共 skill id |
| base_version | 否 | 派生时复制的基准版本 |
| base_updated | 否 | `true` 时，气球标黄，并挂 diff 摘要 |
| diff_summary | 否 | 给人看的差异摘要，不自动覆盖派生版 |

正文写在第二个 `---` 之后。开源示例不写私人路径和凭据。
