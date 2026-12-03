# 迁移说明：abap-adt-mcp-gateway → abap-atlas

本文是这次迁移的记录：为什么迁、迁成什么样、哪些东西会坏、怎么换。
目标仓库：<https://github.com/rogerix4/abap-atlas>

- 迁移时间：2026-12
- 旧契约：335 个固定工具名（18 个动词组 + 3 个 `Gateway*` 门面）
- 新契约：65 个工具 / 208 个 action，130 项能力逐项记录 7.50 与 8.16 的实测结果
- 运行环境：Node.js ≥ 22（旧：≥ 20.11）

---

## 1. 迁移范围

| 项 | 迁移后 |
| --- | --- |
| 代码 | 全部在 abap-atlas，本仓库不再有可运行代码 |
| 工具契约 | 重新设计为「名词 + `action`」，不再是 335 个平铺名字 |
| 文档 | 英文 + 简体中文双语，能力结果按版本逐项实测（`docs/CAPABILITY.md`） |
| 配置 | 文件名不变（`adt-mcp.config.jsonc`），字段有改名与新增 |
| issue / PR | 提到 abap-atlas |

## 2. 迁移原因

### 2.1 工具太多，模型选不动

旧的 335 个名字一次性注册，客户端能过多少是个运气问题，于是有了 `toolPolicy.expose` 的 `gateway` / `core` / `full` / `readonly` 四档。
这不是解决了问题，是让使用者自己挑一个能忍的数量。

abap-atlas 用 65 个工具覆盖同一批能力：一个名词一个工具，动词进 `action` 枚举（`adt_transport action=arm`、`adt_package action=create`）。
配套两条硬规则：

- 每个 action 的必输字段用 JSON Schema 的 `allOf` + `if/then` 写在 `tools/list` 里，模型在调用前读得到；合并后的公共 schema 不把某个 action 的字段变成别人的义务。
- 入参对象是严格的：未声明的键在进入处理函数之前被拒绝并点名，嵌套对象（`objects[]`、`fields[]`、`messages[]`）同样。

### 2.2 HTTP 状态码不是结论

旧契约里「调用成功」和「对象可用」经常差着一层，`activated: true` 也只表示激活接口回的 `200`。

abap-atlas 把结论建立在读回上，四条规则贯穿每个工具：

1. 写入后读回源码，比对**归一化哈希**；不一致是失败，不是警告。
2. 激活返回 `2xx` 之后重读未激活清单；对象仍在清单里就不算激活。
3. 删除回答三件事：`deleted`（本次确实删了）、`gone`（对象确实不在了）、`residual`（系统还留着的账面痕迹）。
4. 能力字典里没有「大概可以」：资源回了 `200` 但正文为空、或脱离另一个字段就没意义时，答 `E_CAPABILITY_MISSING` 并点名资源。

### 2.3 版本差异是数据，不是运行时惊喜

ABAP 7.50 没有 `packages` 集合，8.16 有；有的对象在 7.50 只能靠 bridge。
旧做法是调用失败再说，或干脆写死一条路。

abap-atlas 每个会话读一次 `/sap/bc/adt/discovery`，用声明的集合选路，并把结论写进文档而不是只写进代码：

- `docs/CAPABILITY.md` 一共 130 行，每行一个能力，`7.50` / `8.16` 两列写实测结论（成功 / 该版本无此资源 / 由 bridge 完成）。
- 选路顺序固定：ADT 优先 → 协议允许时重试 → 只有 ADT 明确说「没有这个端点」（`405`、`501`、`uriMappingError`、`ExceptionActionNotSupported`）才走 bridge。校验错误、权限错误、写操作上的 `404` 是系统对那次请求的判决，原样上报，不转成成功。
- 每条被拒的能力写 T100 身份（如 `SADT_RESOURCE 001`）与触发条件。

### 2.4 治理要在请求发出之前

旧的写边界只有一个 `tier`，包和对象名没有边界；`sql` 面靠自觉。

abap-atlas 的判定是有序的四层，任一层都能拒，且都在请求离开服务器之前：

| 顺序 | 层 | 拒绝码 |
| --- | --- | --- |
| 1 | 能力开关（`read` / `write` / `activate` / `data_preview` / `sql`） | `E_CAPABILITY_DISABLED` |
| 2 | 系统模式（`dev` 全开 · `qas` 无写 · `prd` 只读与预览） | `E_MODE_FORBIDDEN` |
| 3 | 可写包白名单 `writePackages` | `E_PACKAGE_FORBIDDEN` |
| 4 | 对象名白名单 `writeObjects` | `E_OBJECT_FORBIDDEN` |

`sql` 额外受 `policy.sqlKeywords` 约束：列表默认为空，所以一条写动词在把动词列进去之前就被拒；`qas` 与 `prd` 无论列表怎么写都只读。
策略属于**系统**而不属于进程：一个进程里开发机可写、生产机只读，根上的 `policy` 只是模板。

### 2.5 稳定性写在机制里，不写在约定里

| 面 | 机制 |
| --- | --- |
| 锁 | 按对象引用计数（一个类的源码与它的 include 是同一个对象）；解锁前等待并复检计数；锁被别的会话占着答 `E_LOCKED` 并给出解法；无主旧锁由 `adt_lock action=gc_run` 判定只能等超时还是只能走 SM12 |
| 会话 | 每系统一套 Cookie 与 CSRF；`403` 换一次新令牌重试一次；连续三次 `401` 阻断该系统直到 `adt_session_reset`，防止错误凭据把账号锁掉 |
| 并发写 | 每系统一条写队列，跨系统并行；同一系统的两次写不交错 LOCK / UNLOCK |
| 并发风险 | 写支持 `If-Match` 与期望 ETag，`412` 答 `E_STALE_WRITE`，不会覆盖没人读过的草稿 |
| 网络 | 连接 / 普通 / 长超时分开（激活、ATC、ABAP Unit、生成的报表走长超时）；只对 `502` / `503` / `504` 与连接重置重试 `GET` / `HEAD`，**写永不重放** |
| 传输 | `adt_transport action=arm` 给对象绑定请求号并带 TTL，写边界复核；没有请求答 `E_TRANSPORT_REQUIRED`，服务端从不替人挑请求 |
| 错误 | 错误码是 `src/kernel/errors.ts` 里的封闭联合，新失败先在那里命名；判决从身份读（异常 `type id`、T100 `msgid`/`msgno`、转储的错误种类），不从文本读——文本会随登录语言变 |

### 2.6 改动要能倒回去

旧仓库把「改了什么」留在日志里。abap-atlas 把被替换掉的源码本身记下来：

- `adt_edit_review`：`list` 看记录，`diff_get` 与当前工作区逐行比对，`undo` 写回旧源码（默认随即激活），`keep` 只标记。
- `adt_workspace`：`pin` 存活动源码基线，`status_get` 告诉你变没变，`drop` 丢掉基线。
- 删除前另存一份 AFF 备份；每个改动类调用向本地 JSONL 台账追加一条（会话、系统、操作者、工具、结果、对象、脱敏参数），源码不入账只记字节数。

### 2.7 通道与身份

旧仓库只有 stdio，这是对的默认，但 BTP 与集中部署要 HTTP。

abap-atlas：stdio 之外可以 `--http` 起 `/mcp` 与 `/health`；`auth.type` 支持 basic / oauth2 / bearer，令牌在过期前刷新；可选入站 JWT 转发（默认关闭），开启后每个调用方拿到自己的会话，Cookie、CSRF 与锁不共用。入站侧有 `apiKey` / `jwt` 校验与 CORS 白名单，`Host` 在无鉴权模式下只允许 loopback。

### 2.8 能力面从「对象生命周期」扩到「一次交付」

旧契约的强项是对象增删改查。一次真正的交付还要过检查、质量门、传输和事后诊断，abap-atlas 把这些并进同一个服务：

- 质量：ATC（含快速修正的列举与套用）、ABAP Unit 与语句覆盖率、源码清理、美化器。
- 运行时：短转储、ST12 跟踪、Cross Trace、SQL Monitor、动态日志点、SLG1 应用日志。
- 数据：表与视图预览、一条只读 `SELECT`（默认连写动词都不给）。
- CDS / RAP：数据定义、访问控制、元数据扩展、服务定义与绑定（含发布）、行为定义与处理器骨架。
- ABAP Cloud：就绪性判定（可按需跑 ATC）与某个对象的 API 发布契约。
- 桥接面：dynpro、CUA 状态与标题、SmartForm、事务码，全部集中在一个 `$TMP` 函数组 `ZBC_ATLAS_BRIDGE`，ABAP 语法下限按 7.31 卡（`npm run abap:gate` 拒绝更新的语法）。

## 3. 破坏性变化

| 旧 | 新 | 影响 |
| --- | --- | --- |
| 335 个平铺工具名 | 65 个工具 + `action` | 调用名要改，见 §4 |
| `GatewayListSystems` / `GatewayListTools` / `GatewayCallTool` | 取消 | 工具清单本身就是契约；`adt_catalog_search` 按 `group` 检索能力 |
| `toolPolicy.expose` 四档 | 删除 | 工具数不再需要档位；裁名单用 `policy.exclude` |
| `systems[].tier`（`dev` / `qa` / `prd`） | `systems[].mode`（`dev` / `qas` / `prd`） | 字段改名；`qa` 写作 `qas`；缺省仍按 `prd` 处理 |
| 写边界 = `tier` | 四层闸门 + `writePackages` / `writeObjects` | 白名单没配就没有写权限，需要显式放开 |
| `ZMCP_ADT_DISPATCH` / `ZMCP_ADT_TEXTPOOL` / `ZMCP_SSF_*` / `ZMCP_WL_*` | 一个 `ZBC_ATLAS_BRIDGE`（`$TMP`） | 旧模块可以留着不删，但不再被调用；文本元素改走 ADT 的 `textelements/programs` |
| `node dist/bin.js` | `node dist/index.js` | 客户端 `args` 改一处 |
| Node.js ≥ 20.11 | Node.js ≥ 22 | 老机器要升级 Node |
| 文档 `docs/TOOLS.md`（335 个名字） | `docs/CAPABILITY.md`（130 项能力）+ `adt_catalog_search` | 查能力的入口变了 |
| 契约文件 `tools/catalog.json` | `src/mcp/catalog-data.ts` + 文档闸门 | 新增能力 = 代码 + 目录记录 + 能力行，三者缺一即闸门失败 |

## 4. 工具对照（按动词组）

旧契约按动词分组，新契约按名词分组，所以对照是**组到落点**，不是逐名一一映射。下面按旧文档里的 18 个动词组给出新落点。

| 旧组（数量） | 新落点 |
| --- | --- |
| `Get*`（67） | `adt_object_read`、`adt_object_bundle`、`adt_object_meta`、`adt_any_object`、`adt_repository`、`adt_system_facts`、`adt_data_preview`、`adt_context`、`adt_element_info`、`adt_keyword_doc` |
| `Read*`（19） | 同上；读回这件事由服务端在每个写工具内部完成，不再是单独一组工具 |
| `List*` | 各工具的 `action=list`：`adt_transport`、`adt_lock`、`adt_edit_review`、`adt_workspace`、`adt_aff files_list`、`adt_inactive_list` |
| `Search*` | `adt_search`（对象名快速搜索）、`adt_text_search`（本地按行号匹配源码） |
| `Create*`（41） | `adt_object_create`、`adt_class_method action=create`、`adt_ddic`、`adt_cds`、`adt_package action=create`、`adt_screen`、`adt_gui_status`、`adt_transaction`、`adt_smartform`、`adt_release_service` |
| `Update*`（40）、`Patch*` | `adt_object_write`、`adt_object_patch`、各工具的 `action=update` / `save` / `set` |
| `Delete*`（42） | `adt_object_delete`（含 `cascade` 依赖代删）、各工具的 `action=delete` |
| `Lock*`（18）、`Unlock*`（17） | `adt_lock`（`list` / `probe` / `gc_run`）；加锁与解锁由写入工具内部完成，不再各成一个工具 |
| `Activate*`（17） | `adt_object_activate`（可批量）、`adt_inactive_list` |
| `Check*`（14）、`Validate*`（16） | `adt_object_check`（可选报告器）、`adt_validate_name`、`adt_cds action=ddl_validation_check` / `bdef_validation_check`、`adt_package action=check` |
| `Run*`（14） | `adt_atc`、`adt_quality`（Unit / 覆盖率 / 清理）、`adt_format`、`adt_transport action=release`、`adt_cloud`、`adt_sql_monitor` |
| `Describe*` | `adt_outline`、`adt_element_info`、`adt_system_capabilities`、`adt_object_bundle` |
| `Handler*` | `adt_cds action=rap_handler_skeleton_create`（RAP 处理器骨架） |
| `Gateway*`（3 个门面） | 取消；直接调 `adt_*` |
| `tools/catalog.json` | `src/mcp/catalog-data.ts` + `npm run` 的文档闸门 |

几条最常见的改名：

| 旧 | 新 |
| --- | --- |
| `GetProgram` / `GetClass` / `GetInclude` | `adt_object_read`（`type` 取 `PROG` / `CLAS` / `PROG/I`） |
| `GetTableContents` | `adt_data_preview` |
| `GetSqlQuery` | `adt_data_sql`（只放行一条只读 `SELECT`） |
| `CreateScreen` / `ReadScreen` / `DeleteScreen` | `adt_screen action=create` / `read` / `delete`（bridge） |
| `GetGuiStatus` / `CreateGuiStatus` | `adt_gui_status action=read` / `create`（bridge） |
| `RunAtc` | `adt_atc action=run` |
| `RunUnitTests` | `adt_quality action=unit_run` |
| `ActivateObject` | `adt_object_activate` |
| `LockObject` / `UnlockObject` | 由写入工具内部完成；单看锁状态用 `adt_lock action=list` / `probe` |

## 5. 迁移步骤

1. **装新的**

   ```bash
   git clone https://github.com/rogerix4/abap-atlas
   cd abap-atlas && npm install && npm run build
   cp adt-mcp.config.example.jsonc adt-mcp.config.jsonc
   ```

2. **改配置**：`systems[].tier` → `mode`（`qa` 改写 `qas`）；删掉 `toolPolicy`；把原来想放开的东西写明：`policy.capabilities`、`writePackages`、`writeObjects`，需要用 `sql` 还要在 `sqlKeywords` 里列出动词。

3. **改客户端**：`args` 从 `dist/bin.js` 改为 `dist/index.js`；`--config` 仍用绝对路径。stdio 之外想要 HTTP 就加 `--http`。

4. **先跑 doctor 再跑第一个读**

   ```bash
   node dist/index.js doctor
   ```

   它解析凭据、取 CSRF、读 discovery，并按系统打印一行生效策略；任一系统失败则以非零退出。

5. **改调用名**：按 §4 把脚本里的旧工具名换掉；`GatewayCallTool` 包一层的地方直接调目标工具。

## 6. 已知边界

abap-atlas 明确不做的几件事，迁移时别指望它们：

- 交互式调试器：一个有状态的调试会话，一次工具调用 hold 不住；共享客户端上设断点会挡住别人的工作。
- 执行任意 ABAP：ABAP 没有沙箱，包白名单约束不了运行期行为。
- 写消息长文本：长文本资源只读，写它等于往经典表里做一次无法验证的插入。
- 启动后台作业、做客户端复制：那属于系统管理事务，不是 ADT 集合。
- 编辑 dynpro / Web Dynpro / BSP / 自由式 UI5：不是 ADT 资源；SmartForm 走整份 XML 的搬运，不做版式编辑。

完整清单与理由见 abap-atlas README 的 “What it does not do”。
