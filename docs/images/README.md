# 说明图

图从 abap-atlas 的文档生成，不是手绘；改动请改源文档后重新生成。

| 文件 | 内容 | 来源 |
| --- | --- | --- |
| `capability-map.png` | 能力全景图：130 项能力 / 13 个功能域 / 3 层（MCP · ADT · Bridge） | Mermaid `flowchart`，按 `docs/CAPABILITY.md` 的章节与「层」列分组 |

能力清单的逐项版本结果不在这里出图，直接看 abap-atlas 的 `docs/CAPABILITY.md`（中文版
`docs/CAPABILITY.zh-CN.md`，130 行，每行写 7.50 与 8.16 的实测）。

## 重新生成

```bash
# 全景图：Mermaid 渲染（mmdc 或任意 Mermaid 预览）
mmdc -i capability-map.mmd -o capability-map.png -b white -w 2400
```
