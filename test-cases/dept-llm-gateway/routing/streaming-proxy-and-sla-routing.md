# 私有模型网关路由核心用例

决策依据为[私有模型网关路由根 ADR](../../../decisions/dept-llm-gateway/routing/0-streaming-proxy-and-sla-routing.md)。

## Concurrent Requests Keep Credentials Isolated And Stream Immediately

风险是并发流量串用个人凭据、SSE 分片被缓冲，或旁路写入故障拖住用户请求。使用凭据不同的并发请求访问同一假上游，让其分段发送 SSE，同时阻塞账本及事件接收端。

| 验证义务 | 证据 |
|---|---|
| 上游逐请求收到原方法、路径、查询参数和对应的 `Authorization`。其他请求与日志、指标、事件均不收到该凭据原值。 | Partial · [并发请求逐一对照方法、路径、查询和凭据](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L44)；[逐请求认证身份和短指纹落账](https://github.com/ondesavoir/dept-llm-gateway/blob/9efd47c94ddd608b9ba2c3bd683041420fccb0dd/cmd/gateway/accounting_test.go#L66)。日志、指标和事件的组合负向检查待真机联调 |
| 下游可在上游保持连接期间读取已到达的分片。异常断流保留已发出的 HTTP 状态与内容，并记录流失败。 | Covered · [分段流式转发](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L44)；[部分流异常中断和故障归类](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L119) |
| 账本写入延迟和失败可独立观测，转发及策略发布均可继续。事件和告警接收端失败时，策略仍按状态切换发布。 | Partial · [账本写入失败时模型流继续，策略切换仍可读取](https://github.com/ondesavoir/dept-llm-gateway/blob/9efd47c94ddd608b9ba2c3bd683041420fccb0dd/cmd/gateway/accounting_test.go#L229)；[告警回调在途时继续拨测和发布结果](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/prober/prober_test.go#L792)。真实投递与策略端到端故障注入由联调验证 |

依据 D1、D3。

## Gateway Stops Upstream Stalls Before Client Fallback Timers

风险是上游挂起被误判为客户端取消。让假上游只发头部、角色声明或心跳，或在首个有效输出后保持连接且不再发送数据。以客户端主动取消作为对照。

| 验证义务 | 证据 |
|---|---|
| 网关在 18 秒时结束仍无有效输出的请求，在输出后连续空闲 25 秒时结束流，分别早于客户端 20 秒和 30 秒的兜底时限。网关不生成心跳。 | Partial · [首输出与流空闲时限定时器](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L337)；[客户端首包兜底](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/local-proxy_test.ts#L267)；[客户端空闲兜底](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/local-proxy_test.ts#L389)。两端同时运行的时限顺序待联调 |
| 每次网关超时只计一次上游故障，已确认的客户端取消从 SLA 样本中排除。 | Covered · [超时、异常断流及独立客户端取消](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L119)；[下游停止读取从 SLA 排除](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L1548) |

依据 D1、D2。

## Only Eligible Requests Affect The Passive Error Rate

风险是无效凭据或无效请求洪峰触发全局降级，或者上游超时逃过计数。从 `HEALTHY` 开始，禁用其他降级触发条件，用可控时钟投放不同结果的模型请求。

| 验证义务 | 证据 |
|---|---|
| 成功请求进入分母，上游 `408`、`5xx`、建连失败和异常断流各贡献一个有效请求和一次故障。其他 `4xx`（含 `499`）与确认的客户端取消不进入分母、分子或 TTFT 样本。拨测维护独立计数。 | Covered · [状态码与客户端取消归因](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L181)；[被动分母与错误率边界](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L11)；[主动拨测与冷却状态](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L119) |
| 滚动 60 秒内至少 10 个有效请求且故障率严格超过 15% 才进入 `DEGRADED`。分别验证 9 个样本、恰好 15%、超过 15% 与窗口外故障。 | Covered · [样本量与错误率阈值](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L11)；[过期故障不计入新窗口](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L64) |

依据 D2、D3。

## Sustained Tail Latency Requires Enough Samples At Every Check

风险是瞬时慢响应、纯元数据或低流量触发降级。从 `HEALTHY` 开始，禁用其他降级触发条件，通过分段流和可控时钟触发检查。

| 验证义务 | 证据 |
|---|---|
| 成功完成的流式请求以首个含实际内容或工具调用输出的事件计算 TTFT。心跳、角色、空输出和纯用量事件不能提前结束计时。非流式耗时不进入 P95。 | Covered · [完整 SSE 和真正有效输出](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L323)；[非流式响应使用独立耗时](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/gateway/gateway_test.go#L1692) |
| 每 10 秒检查最近 60 秒内至少 10 个样本。P95 连续两分钟每次检查均严格大于 15 秒才降级。插入样本不足或 P95 恰为 15 秒的检查后，必须重新累计完整两分钟。 | Covered · [P95 持续时间、样本与等阈值断点](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L77) |

依据 D2、D3。

## Active Probes Require Timely Valid Streaming Output

风险是只有 HTTP 成功或心跳就被记为健康，或拨测混入用户用量与被动 SLA。用假上游检查拨测请求，控制首个有效输出的时刻和响应结构，并检查用量和指标。

| 验证义务 | 证据 |
|---|---|
| 拨测使用独立的监控凭据，发送带占位工具（dummy tool）的极简流式请求。 | Covered · [拨测授权、模型、占位工具和流式参数](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/prober/prober_test.go#L71) |
| 只有 `200`、10 秒内收到首个有效输出且响应结构合法时才记成功。非 `200`、只有心跳或角色的流、迟到的有效输出与结构异常均不能记成功。 | Covered · [非 200、无有效内容、迟到和结构异常的拨测](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/prober/prober_test.go#L237)；[截断流失败](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/prober/prober_test.go#L582) |
| 分别让监控专用凭据收到 `401` 和 `403`，均记录为 `auth_error` 并立即发出高优告警。已有两次连续失败时，认证错误不增加失败计数，也不会触发降级。 | Partial · [401 与 403 的主动拨测归类](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/prober/prober_test.go#L516)；[两次故障后的认证错误不增加失败次数](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L119)；[告警异步投递与失败独立观测](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/prober/prober_test.go#L792)。生产告警投递待联调 |
| 拨测用量标记 `is_probe`，拨测结果只进入独立的拨测计数。指标标签不含凭据、请求内容或取值无界的高基数字段。 | Covered · [拨测来源、系统账号及标记在装配后保留](https://github.com/ondesavoir/dept-llm-gateway/blob/9efd47c94ddd608b9ba2c3bd683041420fccb0dd/cmd/gateway/accounting_test.go#L193)；[拨测指标标签限值](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/metrics/metrics_test.go#L111)；[独立状态机计数](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L119) |

依据 D2。

## Half Open Keeps Company Until Probes Confirm Recovery

风险是缺少连续健康信号时过早回切，或半开期间已知故障时仍继续回切。启动单实例，用可控时钟和拨测结果驱动降级、冷却与恢复，同时保留可注入故障的在途私有请求。

| 验证义务 | 证据 |
|---|---|
| 启动时内存计数为空，状态为 `HEALTHY` 且发布 `private`。每 20 秒发起拨测，连续三次失败即发布 `company`。进入 `HALF_OPEN` 须同时满足 180 秒冷却和连续五次拨测成功。 | Covered · [立即运行及拨测周期](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/prober/prober_test.go#L416)；[降级、冷却和成功次数](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L119) |
| 半开继续发布 `company`，只用本轮发起的拨测结果计时。结果间隔恰为 60 秒可继续计时，超过 60 秒从下一次有效成功重新计时。持续满两分钟且收到有效成功结果后，状态和策略一次切回 `HEALTHY` / `private`。 | Covered · [半开只消费本轮结果并按断档重算](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L119) |
| 半开期间出现计入失败的拨测结果，或在途私有请求发生上游故障时，立即回到 `DEGRADED`，重新累计冷却和成功次数。重启后从 `HEALTHY` 和空计数开始。 | Partial · [半开在途请求失败](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L176)；[半开拨测失败清空本轮成功](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L196)。重启行为仍需跨进程证据 |
| 冷却已满且已有四次连续成功时，监控凭据的 `401` 或 `403` 不能作为第五次成功进入半开。半开期间的认证错误既不触发降级，也不计为有效结果或推进回切。若有效结果间隔因此超过 60 秒，须从下一次有效成功重新计时，期间继续发布 `company`。 | Covered · [监控认证错误不刷新半开有效结果时间](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/circuit/circuit_test.go#L119) |

依据 D2、D3。

## Clients Use Fresh Policy And Respect Local Fallback Permission

风险是缓存或迟到的策略导致错误选路、个人凭据跨源，或异常应答越过降级授权。以假策略服务返回正常、迟到及错误结果，并观察实际选路和重试。

| 验证义务 | 证据 |
|---|---|
| 策略端点返回完整的 `200` JSON 快照和 `Cache-Control: no-store`。私有请求仅发往策略端点同源的 HTTPS 网关 origin 下的 `/v1/*`。HTTP 回环例外仅适用于开发和测试，且保持同源。 | Covered · [网关策略端点、完整快照和 no-store](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/cmd/gateway/main_test.go#L13)；[拒绝跨源策略](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L458)；[HTTPS 与回环例外](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L437) |
| 客户端接纳重启后新拉取的有效快照，版本只用于识别快照。较晚发起的拉取已应用 `target=private` 且允许本地降级的有效快照时，较早拉取迟到的有效快照、HTTP 故障和无 HTTP 响应的网络故障都不改变选路、快照或重试状态。 | Partial · [较旧请求迟到失败](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L688)；[较旧请求迟到成功](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L726)；[旧失败不驱动降级](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/model-router_test.ts#L2049)。真实重启后的跨进程快照交替待联调 |
| 单次拉取从发起到读完响应体总计最多 5 秒。分别验证响应头超时、在时限快到时收到 `200` 响应头但响应体迟迟未读完，以及读取响应体中途断开。三者均判为不可达并退避重试，冷启动也能进入下一次重试。 | Partial · [请求时限与挂起的响应头](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L257)；[收到 200 后响应体停滞](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L393)；[无策略时重试](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L539)。响应体中途断开与重试组合缺少直接证据 |
| 服务端发布 `company` 时选用备用模型。网络故障、读取响应体超时或中断，以及 `502`、`503`、`504` 只在最后有效策略允许时触发本地降级。其他非 `200`、重定向及完整读取后判定无效的内容均不触发本地降级，客户端不跟随跳转。 | Covered · [服务端 company 策略](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/model-router_test.ts#L1615)；[服务不可达与应答异常区分](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L298)；[禁用重定向](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L352)；[最后策略禁用本地降级](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/model-router_test.ts#L1595) |
| 冷启动无有效策略时拒绝创建会话和发送 prompt，按 2、4、8、16 秒后以 30 秒为基准继续重试。退避及正常轮询间隔应用 ±20% 抖动。 | Partial · [冷启动重试间隔与抖动](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L593)；[常规轮询抖动](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/policy-client_test.ts#L665)；[无策略时模型代理本地拒绝](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/local-proxy_test.ts#L353)。需要真实客户端进程联调验收 IPC 会话和 prompt 拒绝 |

依据 D3。
