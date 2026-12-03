# abap-adt-mcp-gateway → abap-atlas

> **本仓库停止开发，项目已迁移到 [github.com/rogerix4/abap-atlas](https://github.com/rogerix4/abap-atlas)。**
>
> 这里不再承载代码，只保留迁移说明：为什么迁、迁成了什么、怎么换过去。
> 新的 issue、PR、文档、发布都在 abap-atlas。

| | |
| --- | --- |
| 新地址 | <https://github.com/rogerix4/abap-atlas> |
| 旧契约 | 335 个固定工具名，`gateway` / `core` / `full` / `readonly` 等曝光档位 |
| 新契约 | **65 个工具 / 208 个 action**，语法定名 `adt_*`，未声明的参数在进入处理函数前被拒绝 |
| 能力口径 | **130 项能力**逐项标注 7.50 与 8.16 的实测结果 |
| 运行环境 | Node.js ≥ 22；ABAP 7.50 – 8.16 |

---

## 1. 一句话

旧的 gateway 是「一个固定 335 个工具名的契约」，每个工具各管一件事，写没写进去由 HTTP 状态码回答。

abap-atlas 把动词收进 `action`，把「写成功」改成**写完读回比对**，把「这个版本能不能做」改成**先读 discovery 再决定走 ADT 还是 bridge**。
工具少了，能说清的事多了。

## 2. 为什么迁移

六条原因，每条都说清「旧的在哪儿疼」和「新的怎么做」。展开版见 [MIGRATION.md](MIGRATION.md)。

| # | 旧 gateway 的问题 | abap-atlas 的做法 |
| --- | --- | --- |
| 1 | 335 个工具名占满上下文，模型选错工具；参数 schema 合并后每个字段都变成可选 | 65 个工具按名词聚合，动词进 `action`；每个 action 的必输字段用 JSON Schema `allOf` + `if/then` 声明，调用前就能读到 |
| 2 | `200` 不等于写进去了：ADT 会为一个尚不可用的对象回 200 | 写入后读回源码比对归一化哈希；激活后重读未激活清单；删除后三重求证（`deleted` / `gone` / `residual`）。不一致按失败报 |
| 3 | 能力靠猜：某个版本有没有这个资源，只有调用失败才知道 | 每个会话先读一次 `/sap/bc/adt/discovery`，按声明的集合选路；缺资源才走 bridge，bridge 只兜底（`405` / `501` / `uriMappingError`） |
| 4 | 治理散落：`tier` 只管写不写，包名、对象名、SQL 没有边界 | 四层闸门按序判定——能力开关 → 系统模式 → 可写包 → 对象名白名单，全部在请求发出前拒绝；`sql` 默认全禁，只放行列出的动词 |
| 5 | 稳定性靠约定：锁丢了靠人查，会话过期靠重试碰运气 | 锁按对象引用计数并在磁盘记账，`E_LOCKED` 给出解法；`403` 刷新一次令牌重试，连续 `401` 阻断该系统的会话；写请求永不重放；写带 `If-Match`，`412` 答 `E_STALE_WRITE` |
| 6 | 改了什么只留在日志里 | 每次写入先记下被替换的源码，可 `diff`、可 `undo`；删除前留备份；本地 JSONL 台账记下工具、对象与脱敏参数 |

架构层面还有一条硬约束：`mcp → features → sap → kernel` 单向依赖，`npm run arch:gate` 用静态导入图断言没有反向边、没有环；十一条不变量写进代码并由离线测试覆盖，破坏它们算缺陷而不是取舍。

## 3. 新的能力面

### 3.1 全景图

**130 项能力 · 13 个功能域 · 3 层**（MCP 自身实现 / ADT 直连 / Bridge 补位）：

<img src="docs/images/capability-map.png" width="100%" alt="abap-atlas 能力全景图：130 项能力、13 个功能域、3 层">

### 3.2 能力清单

逐项写清 7.50 与 8.16 能做什么、被拒时是哪个 T100 身份，共 130 行，每行一个能力：

清单在 abap-atlas 仓库的 `docs/CAPABILITY.md`，中文版是 `docs/CAPABILITY.zh-CN.md`。

### 3.3 按域看

| 域 | 内容 |
| --- | --- |
| 平台与治理 | 多系统配置、会话与 CSRF、能力开关、模式、白名单、传输绑定、写入审计、源码基线 |
| 生命周期 | 名称校验 → 创建 → 加锁写入 → 语法检查 → 激活 → 删除，每步带读回 |
| 仓库与上下文 | 快速搜索、本地源码检索、对象 URI、关系图、ABAP Doc、权限对象 |
| 源码对象 | 读取 / 大纲 / 版本历史 / where-used / 类型层级 / 重命名 / 类方法 / 函数模块 |
| 字典 | 表、结构、数据元素、域、表类型、锁对象、搜索帮助、消息类 |
| CDS 与 RAP | 数据定义、访问控制、元数据扩展、服务定义与绑定（含发布）、行为定义与处理器骨架 |
| 增强 | BAdI 定义与实现、增强点、隐式钩子 |
| 传输 | 请求与任务、创建、diff、`arm` 绑定、检查、释放 |
| 质量 | ATC（含快速修正）、ABAP Unit 与覆盖率、源码清理、美化器 |
| 运行时 | 短转储、ST12 跟踪、Cross Trace、SQL Monitor、动态日志点、SLG1 |
| 数据 | 数据预览、一条只读 `SELECT` |
| Bridge | 经典屏幕（dynpro）、CUA 状态与标题、SmartForm、事务码 |
| ABAP Cloud | 就绪性判定与 API 发布契约 |

## 4. 怎么换过去

```bash
git clone https://github.com/rogerix4/abap-atlas
cd abap-atlas && npm install && npm run build
cp adt-mcp.config.example.jsonc adt-mcp.config.jsonc
node dist/index.js doctor        # 解析凭据 → 取 CSRF → 读 discovery → 打印每个系统的生效策略
```

客户端配置只有入口变了（`dist/bin.js` → `dist/index.js`），其余仍是 stdio：

```json
{
  "servers": {
    "abap-atlas": {
      "type": "stdio",
      "command": "node",
      "args": ["<绝对路径>/dist/index.js", "--config", "<绝对路径>/adt-mcp.config.jsonc"]
    }
  }
}
```

需要改的三处：

1. **配置字段**：`systems[].tier` → `mode`（`dev` / `qas` / `prd`，缺省即 `prd`）；`toolPolicy` 移除，改为 `policy.capabilities`、`writePackages`、`writeObjects`、`sqlKeywords` 与 `exclude`。
2. **调用形态**：`GatewayCallTool { tool, arguments }` 不再需要，直接调工具名；`GetProgram` → `adt_object_read`，`GetTableContents` → `adt_data_preview`，`RunAtc` → `adt_atc`。
3. **桥接模块**：旧的 `ZMCP_*` 一组模块收敛为一个 `$TMP` 函数组 `ZBC_ATLAS_BRIDGE`，只在 dynpro、CUA、SmartForm、事务码这些 ADT 没有资源的面上参与。

逐条对照见 [MIGRATION.md §4](MIGRATION.md#4-工具对照按动词组)。

## 5. 文档

| 文档 | 内容 |
| --- | --- |
| [abap-atlas](https://github.com/rogerix4/abap-atlas) | 安装、配置、能力清单、架构与不变量、安全模型；每页都有简体中文版（`*.zh-CN.md`） |
| [MIGRATION.md](MIGRATION.md) | 本仓库的迁移说明：原因、破坏性变化、工具对照、迁移步骤 |

## 6. 许可

本仓库只含说明文字与两张图，沿用 gateway 的 MIT（[LICENSE](LICENSE)）。
abap-atlas 本身使用自己的许可（Apache-2.0 + Non-Commercial Term），以该仓库的 LICENSE 为准。
