# 长历史流式绑定投影核心用例

本文件依据[长历史流式绑定投影决策](../../../../../decisions/desktop/core/agent/session/20261211-streaming-binding-history-projection.md)（`approved`）维护验证义务。
桌面实现由 [circus#1735](https://github.com/ora-space/circus/issues/1735) 运行 2 承接，合并后于运行 3 回填固定提交的直接证据，并同步更新 `identity-bindings-and-diagnostics.md` 与 `native-session/read-only-native-session-browser.md` 中涉及旧 8 MiB 文件前缀截断的证据描述。

## Long history over 8 MiB streams bindings without blocking unrelated native resumes

- 风险：单个 Ora 会话的对话正文超过 8 MiB 即触发截断 `Incomplete`，导致整机所有无关外部原生会话失去恢复命令，或流式读取跳过 > 8 MiB 之后的 `AgentSwitched` 造成 Ora 自建会话漏标；仅断言投影结果时，先整文件读入再过滤的实现同样能通过，内存上界无法从结果区分。
- 前置状态：Ora 会话 S1 的历史 JSONL 超过 8 MiB，开头为 `Meta`（绑定旧 id `A1`），中段包含超过 8 MiB 的大量 `Update` 行（含单行超过 1 MiB 的合法 `Update` 记录），在 8 MiB 偏移之后出现 `AgentSwitched`（切至 `A2`）与 `sessions` 当前行一致；本地原生存储存在 `A1`、`A2` 以及无关外部原生会话 `E`。
- 触发：执行原生会话列表查询、对 `A1`/`A2`/`E` 分别请求生成恢复命令，以及对 S1 执行会话诊断绑定查询。
- 必须成立：流式投影在不整文件读入的前提下读出 `Meta` 与 8 MiB 偏移之后的 `AgentSwitched`；S1 诊断查询返回 `Readable` 与完整绑定段；`A1` 与 `A2` 在原生会话浏览器中均标 `origin: "ora"` 且恢复命令被拒绝；无关外部会话 `E` 标 `origin: "external"` 且正常生成恢复命令；查询前后历史文件字节不变。
- 禁止结果：在 8 MiB 处截断文件并标 `Incomplete`；因跳过超长 `Update` 行丢失后续 `AgentSwitched`；把 `A1` 漏标为 `external`；拖垮无关外部会话 `E` 的恢复命令。
- 决策依据：长历史流式绑定投影 D1、D2，不变量 1、2。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| > 8 MiB 历史（含 > 1 MiB 单条 `Update` 行及 8 MiB 之后的 `AgentSwitched`）断言诊断查询 `Readable`、旧/当前绑定均标 `ora` 且拒生成命令、无关外部会话标 `external` 并正常生成恢复命令。 | Missing | 待 circus#1735 运行 2 实现后于运行 3 回填直接证据。 |
| 使用同一长历史夹具观测读取缓冲峰值，断言单行缓冲不超过 1 MiB，且跳过超长 `Update` 时不会积攒整行或整文件正文。 | Missing | 待 circus#1735 运行 2 实现后于运行 3 回填直接证据。 |

## Same-seq tool updates stay readable while binding seq conflicts still fail closed

- 风险：正常工具调用在落盘后以同一 `seq` 追加 `Update` 更新时被误判为 `Incomplete`，导致健康会话拖垮全机恢复命令；放宽 `Update` 同 `seq` 校验时又可能弱化对 `Meta`/`AgentSwitched`/`Gap` 冲突或损坏行的失败关闭保护。
- 前置状态：情形一：健康 Ora 会话历史含 `Meta` 与两条共享同一 `seq`、内容不同的合法 `Update` 行（模拟已落盘工具调用更新）；情形二：历史含两条共享同一 `seq`、内容不同的 `AgentSwitched` 行；情形三：历史含 `Gap` 行、无法识别顶层 `type` 的损坏行，或缺少末尾 `\n` 的截断尾行。
- 触发：分别执行会话诊断绑定查询与原生会话归属投影/恢复命令请求。
- 必须成立：情形一判定为 `Readable`，所有绑定段完整，无关外部原生会话恢复命令正常放行；情形二与情形三一律判定为 `Incomplete`，保留可验证前缀与当前 `live` 段，原生会话恢复命令失败关闭。
- 禁止结果：把合法 `Update` 同 `seq` 更新判为冲突或 `Incomplete`；忽略 `Meta`/`AgentSwitched`/`Gap` 的同 `seq` 冲突、显式 `Gap`、无识别类型的损坏行或未换行尾行而宣称 `Readable`。
- 决策依据：长历史流式绑定投影 D3，不变量 3、5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 含正常工具调用同 `seq` `Update` 更新的历史断言诊断与归属投影均 `Readable` 且不阻塞外部恢复命令；绑定/缺口同 `seq` 冲突、`Gap`、无法识别类型的损坏行与未换行尾行各断言 `Incomplete` 并失败关闭。 | Missing | 待 circus#1735 运行 2 实现后于运行 3 回填直接证据。 |

## Binding budget, single-line cap, and 1 GiB protection limit fail closed with diagnostic identity

- 风险：异常膨胀的绑定记录、超长非法/绑定行或超过 1 GiB 的异常历史文件导致内存或磁盘扫描无界；或只做一次元数据预检、扫描期间文件继续增长越过 1 GiB 预算而未被计入；或触发 1 GiB 保护上限失败关闭后，诊断面板未指明是哪一个会话与哪一个历史文件，或错误泄露宿主绝对路径。
- 前置状态：情形一：匹配到的 `Meta`/`AgentSwitched`/`Gap` 原始字节总量超过 8 MiB；情形二：单行超过 1 MiB 缓冲上限，且分别为超长 `AgentSwitched` 行、缺少结尾 `\n` 的超长行、前缀无法识别为已知非绑定类型的超长行；情形三：历史文件大小超过 1 GiB 异常文件保护上限（可经可注入上限或稀疏/元数据夹具触发）；情形四：元数据预检时文件未超限，扫描期间继续追加越过 1 GiB 字节预算。
- 触发：分别执行会话诊断绑定查询、渲染会话诊断面板与执行原生会话归属投影/恢复命令请求。
- 必须成立：四种情形一律返回 `Incomplete`（保留已验证前缀与当前 `live` 段）且原生会话恢复命令整体失败关闭；情形四在扫描到达字节预算时立即停止，预检通过不构成放行依据；情形三在 `SessionBindings::Available` 中携带结构化超限诊断信息，诊断面板显式写明受影响的 Ora 会话 id 与受控相对历史文件名（`<shard1>/<shard2>/<session_id>.jsonl`），且响应、界面与日志均不含宿主绝对路径、原始 JSONL 或敏感内容。
- 禁止结果：超过 1 MiB 单行缓冲时扩容整行分配；超过 8 MiB 匹配绑定总量或 1 GiB 异常保护上限仍继续放行外部恢复命令；只靠元数据预检判定上限而不累计扫描字节（含丢弃的正文）；诊断响应或界面泄露宿主绝对路径；触发 1 GiB 保护上限时只给泛化文案而不指明具体会话与文件。
- 决策依据：长历史流式绑定投影 D2，不变量 2、3、4。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 8 MiB 匹配绑定总量超限、三类超 1 MiB 单行异常、1 GiB 异常文件保护上限各自断言 `Incomplete` 与恢复命令失败关闭；1 GiB 超限断言诊断查询与前端面板显式展示 Ora 会话 id 与受控相对历史文件名，且不泄露宿主绝对路径或原始内容。 | Missing | 待 circus#1735 运行 2 实现后于运行 3 回填直接证据。 |
| 预检通过、扫描期间文件增长越过 1 GiB 字节预算（丢弃的正文字节计入预算）时，断言扫描立即停止并 `Incomplete`、恢复命令失败关闭。 | Missing | 待 circus#1735 运行 2 实现后于运行 3 回填直接证据。 |

## In-process projection cache reuses unchanged histories and invalidates on change or removal

- 风险：每次原生会话列表或恢复命令请求都全量重扫全库历史造成延迟放大；反之若缓存失效不严，新增切换记录后命中旧缓存会漏标 Ora 自建会话，或历史文件缺失/不可读后仍返回旧缓存的 `Readable` 破坏失败关闭；撤销读权限不改变 `len` 与 `mtime`（`metadata` 仍成功），只靠 `stat` 命中会把本应失败关闭的恢复命令放行；把当前绑定或 `live` 段缓存下来会被同 Agent 重建后的会话行遮蔽。
- 前置状态：多个可见 Ora 会话各自拥有可读历史 JSONL；按序执行：① 连续两次归属投影（文件未变）；② 向其中一份历史追加新 `AgentSwitched`（文件 `len` 与/或 `mtime` 变化）；③ 删除某份历史；④ 撤销某份已缓存历史的读权限（`len` 与 `mtime` 不变、`metadata` 仍成功、只读打开失败）；⑤ 同 Agent 重建只更新 `sessions` 当前行、历史文件不变；⑥ 软删除某个 Ora 会话。
- 触发：每步执行原生会话归属投影（列表查询与恢复命令校验）。
- 必须成立：步骤 ① 命中进程内 `(path, len, mtime)` 缓存（命中前已完成 `metadata` 与只读打开验证），不再重读未变更文件内容；步骤 ② 立即失效重扫，新切换出的绑定 id 标为 `origin: "ora"` 且拒绝恢复命令；步骤 ③ 与 ④ 不得回退旧缓存，直接失败关闭（`complete = false`）并清除旧缓存项；步骤 ⑤ 当前绑定与 `live` 段来自 `sessions` 行，重建后的新 id 标为 `origin: "ora"` 且不被缓存里的历史绑定遮蔽；步骤 ⑥ 回收已删除会话的缓存项；全程不在磁盘写入任何缓存文件。
- 禁止结果：文件追加后仍命中旧缓存漏标新绑定；文件删除或不可读（含 `metadata` 成功但只读打开失败）后返回缓存的 `Readable`；把当前绑定或 `live` 段存进缓存导致同 Agent 重建后的新 id 被旧值遮蔽；将缓存落盘到外部存储或会话目录；长期保留已删除会话的缓存项。
- 决策依据：长历史流式绑定投影 D4，不变量 6。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 断言未变更文件复用进程内缓存、追加新绑定立即失效重扫并标 `ora`、文件删除/不可读立即失败关闭不吃旧缓存、软删除会话回收缓存项，且全程无磁盘缓存文件写入。 | Missing | 待 circus#1735 运行 2 实现后于运行 3 回填直接证据。 |
| `metadata` 成功、只读打开失败（撤销读权限，`len` 与 `mtime` 不变）时断言不复用旧缓存、归属投影失败关闭并清除该路径缓存项。 | Missing | 待 circus#1735 运行 2 实现后于运行 3 回填直接证据。 |
| 同 Agent 重建只改 `sessions` 行、历史文件不变时，断言当前绑定与 `live` 段每次从会话行读取，重建后的新 id 标 `ora` 且不被缓存遮蔽。 | Missing | 待 circus#1735 运行 2 实现后于运行 3 回填直接证据。 |
