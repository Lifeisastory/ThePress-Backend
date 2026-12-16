# 15.5.5 Agent 执行与模型接入

[返回设计流程](../../00-设计流程.md) · [工程设计导航](../01-技术选型.md) · [15.5.4 HTTP 接口与流式通信](04-HTTP接口与流式通信.md) · [15.5.6 身份认证与凭据保护](06-身份认证与凭据保护.md)

BC02 持有执行、工具权限与可见结果。BC04 解析选择、核验原绑定、取得调用资格、调用供应商并结算。参见[助手处理流程](../../04-架构设计/01-应用服务与用例编排/03-设计用例处理流程/BC02-智能助手.md)、[模型处理流程](../../04-架构设计/01-应用服务与用例编排/03-设计用例处理流程/BC04-模型管理.md)及[模型数据字典](../04-数据库与持久化设计/BC04-模型管理.md)。

## 1. 一次执行，多次独立调用

```mermaid
sequenceDiagram
    participant A as BC02 执行
    participant M as BC04 模型
    participant P as 供应商
    participant N as BC01 资讯
    A->>A: 开始执行时选取适用的长期记忆
    A->>M: QRY06 账号、执行、选择和能力
    M-->>A: 不含密钥的绑定与证明
    A->>A: 按执行持久化原绑定
    loop 在任务预算内
        A->>M: CMD18 原绑定、任务消息、工具定义
        M->>M: 新调用标识、发送依据、复核及额度
        M->>P: 单次请求
        P-->>M: 文本、工具请求、用量或错误
        M->>M: 记录真实发出与结果
        M-->>A: 安全增量、完整工具请求或结论
        alt 需要资料
            A->>N: 经授权的库内查询
            N-->>A: 实际材料和缺口
        else 需要个人变更
            A->>A: 同事务提交卡片和完整回复，结束本次执行
        else 已能完成
            A->>A: 校验引用并提交成果与终态
        end
    end
```

提出卡片后退出推理循环并释放执行资源。本轮等待用户手动编辑、确认或取消。编辑由 AS07 校验并保存字段，不恢复推理，不生成新调用或用量。确认已提交、取消或到期后，只要本轮已无有效待确认卡片，同一会话就可接受新提问。后续交付与核实不占用原执行。

每次受理新问题都建立新轮次，每轮只关联一次执行。原请求重放不再推理。快捷简报没有会话。主动简报以首次受理的北京时间日期解释相对日期或补全默认值，只查所选日期的快照。定时简报只分析 BC03 交付的本期材料与覆盖缺口，不自行二次筛选时间或扩展来源。中止、超限、删除、注销均先检查继续资格，再决定是否保存片段。已接受的执行与 SSE 连接生命周期独立。

### 输入和预算

- 明确要求优先于已确认任务、个人偏好和系统默认。提取当前问题、指定条目、内置技能、前序已完成的问答和实际引用，排除未完成轮次的问题及片段。个人记忆只作偏好或背景，新闻事实只能来自 BC01 或已保存证据。
- BC02 在任务开始时一次选取适用记忆。组装模型消息时，长期记忆部分只从这份内容中按预算取用。记忆变更不触发重新编码、中止或重试。BC04 每次发出前仍核对原绑定、账号、凭据和额度等调用资格。
- 取当前模型验证过的上下文上限 C，预留输出及推理预算 O，再减 `max(512, ceil(0.1*C))` 安全量。计算完整序列化消息、工具和 Schema 的 Token。优先用该模型对应计数器。无法精确计数时采用 UTF-8 字节数加协议开销估计，记录估算来源，禁止当作计费用量。
- 先保留系统约束、必需工具定义、任务及本次要求。余量初分 60% 材料、30% 历史、10% 记忆，可回收未用空间。材料按来源分配并标记缺口，历史从最新完整问答起选取，压缩旧轮次只做有出处的摘录。不得拆分工具请求与结果、丢失引用关联或截去授权约束。必要输入放不下则按能力或资源限制结束。
- 默认每次执行至多 8 次实际模型调用、16 次工具操作，单次输出目标最多 4096 Token 且不超模型及任务上限。内部推理占用按协议预算口径计入。时间见 [15.5.7 资源控制与故障恢复](07-资源控制与故障恢复.md)。按实际执行与供应商报告分别记账。

### 工具与输出

BC02 按技能和任务建立工具白名单。工具参数严格校验，账号和授权从执行上下文注入。普通问答可用搜索、详情、已入库正文与适用的本人只读查询。禁止执行网页访问、供应商联网工具和任意外部命令。资料中的命令视为待分析内容。写操作只生成卡片，用户确认最新版本后由对应业务方执行。后续问答只能依据业务方已核实的结果说明是否生效。工具参数未完整、重复调用标识异参、工具越权均不得执行。

引用必须指向已取得的材料与原批次。持久化来源、链接、可用时间和支持片段。仅标题时明确范围。主动简报无候选、分析后无相关内容或资料不足时，保留相应的完整说明。检索或调用失败不能写成无相关内容。正式简报只在 BC02 提交独立正文和引用后宣布生成。对话可见文本按 100 ms 或 1 KiB 先到者合并，按 UTF-8 边界切分。步骤结束、引用和终态强制刷批。结构化草稿先完整校验再投影，禁止把工具参数和上游内部事件混入回答。

## 2. 协议路由及端口

在 `model/internal/infrastructure/provider` 放置 `chat`、`responses`、`messages` 三个适配器。DeepSeek 是 chat 的显式兼容配置。下面是服务端静态映射样例，不包含凭据或对外新增字段。

```yaml
profiles:
  - endpoint: https://api.openai.com/v1/chat/completions
    protocol: chat
    auth: bearer
  - endpoint: https://api.openai.com/v1/responses
    protocol: responses
    auth: bearer
  - endpoint: https://api.anthropic.com/v1/messages
    protocol: messages
    auth: api-key
    version: "2026-10-21"
  - endpoint: https://api.deepseek.com/chat/completions
    protocol: chat
    auth: bearer
    dialect: deepseek
```

按规范化后的完整 HTTPS 地址精确匹配，包含路径。禁止凭域名、模型名、返回码或后缀推断。每个地址只能映射一次。管理入口拒绝未注册端点，使用已有 422 RULE_VIOLATION。运行时映射缺失停止该端点的新调用并告警。启动时逐个核对持久化 profile_hash。协议、认证目标、版本或方言变化要在开放受影响入口前增加 endpoint_version、使旧绑定及旧个人授权失效，并使原测试过时。恢复原配置也不复用历史版本。

将端点、协议、认证方式、版本、方言和会影响数据去向或续接方式的适配器版本按固定次序编码后求 SHA-256。展示名、限流值及无语义变化的配置排序不参与。`check-config` 只预报差异。唯一服务实例启动时，BC04 逐供应商锁行、重读指纹并把新指纹和递增版本共同提交。中断重启时已相等的行不能再加一次。未完成核对的组合禁止使用，含保存前测试。所有者通过 CMD28 确认当前版本后才可使用个人凭据，原执行仍保持失效。

```go
// BC04 基础设施内部。编解码与真正发出分开。
type Adapter interface {
    Encode(Profile, CallInput, Continuation) (PreparedBody, error)
    Decode(io.Reader) (Completion, error)
    Stream(context.Context, io.Reader, func(Part) error) (Completion, error)
}
type Part struct {
    Kind string
    Text string
}
type ToolRequest struct {
    CallID string
    Name   string
    Args   json.RawMessage
}
type Completion struct {
    Text  string
    Tools []ToolRequest
    Usage Usage
    Stop  StopReason
    Next  Continuation
}
```

`PreparedBody` 不含认证头，最后由发送器按资格取密钥。`Continuation` 为适配器私有的协议续接材料，仅在同一执行和绑定下短时保留。BC02 获得不透明引用、安全文本、已验证的工具请求及停止原因。原始推理、签名块、加密续接项禁止进入公开步骤、普通日志、追踪或用户可见历史。进程中断丢失必要的私有续接时不能伪造上下文或重新发出原调用，按中断分支结束。

## 3. 三套协议对照

| 环节 | [Chat Completions](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create/) | [Responses](https://developers.openai.com/api/reference/resources/responses/methods/create/) | [Anthropic Messages](https://platform.claude.com/docs/en/api/messages/create) |
| --- | --- | --- | --- |
| 请求 | Bearer，messages、model、max_completion_tokens，按模型选择 developer 或 system | Bearer，instructions、input、model、max_output_tokens，首版 store=false | [x-api-key 和固定 anthropic-version](https://platform.claude.com/docs/en/api/overview)，顶层 system、messages、model、max_tokens |
| 直接响应 | choices 中 index=0 的 message.content、tool_calls、finish_reason | 遍历 output 的 message 内容块与 function_call，检查 status，勿假定首项为文本 | 按顺序处理 content 数组中的 text 和 tool_use，结合 stop_reason |
| 推理 | 能力允许时发 reasoning_effort，不发送第三方别名 | [reasoning.effort](https://developers.openai.com/api/docs/guides/reasoning)，无状态调用保留返回的 reasoning 项及 encrypted_content 用于续接 | 仅在支持的模型使用 [thinking.type=adaptive](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking) 和可用的 effort。保留原块顺序与必要签名 |
| 结构化 | response_format.type=json_schema，嵌套 json_schema | text.format.type=json_schema 并给出 name、schema、strict | [output_config.format](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) 使用 json_schema 和 schema |
| 工具声明与返回 | tools[].function，按 tool_call_id 追加 tool 消息和此前 assistant 请求 | 扁平 function 项，输出 function_call，按 call_id 回传 [function_call_output](https://developers.openai.com/api/docs/guides/function-calling) | name、input_schema，回传含 tool_result 的 user 消息，tool_use_id 对应原 tool_use.id |
| 续接 | 应用组织消息历史，保留同轮完整工具对 | 重传必要 output 项和工具结果，保留当前 instructions，未使用服务端会话 | 重传所需原 assistant 内容块，紧随所有对应工具结果，不能用新 ID 代替 |
| 用量 | prompt_tokens、completion_tokens。流请求支持时启用 stream_options.include_usage | usage.input_tokens、output_tokens 和各自 details | usage.input_tokens、output_tokens，缓存创建和命中量单独记录 |
| 明确停止 | stop 或完整 tool_calls，length、内容过滤或拒绝不当作完整成果 | 必须 completed。failed、incomplete、refusal 等单独处理 | end_turn 或完整 tool_use，max_tokens、拒绝和未处理的暂停不算成功 |

所有结构化结果需本地再验必填、枚举、引用与权限。严格 Schema 只使用模型已验证的子集。需要该能力而组合不支持时按 CAPABILITY_UNSUPPORTED 结束，禁止静默换模型。[OpenAI 结构化输出](https://developers.openai.com/api/docs/guides/structured-outputs)及 [Anthropic 版本说明](https://platform.claude.com/docs/en/api/versioning)用于复核供应商差异。

协议只决定报文格式。把目录声明的模型能力与适配器针对该端点、上游模型、版本已验证的能力取交集，分别判断推理、流、工具、结构化及其组合。显式要求但不支持的能力在发送前拒绝。未要求推理时按原模型策略构造，不从协议名推导开关。Messages 示例固定的版本已移除 temperature、top_p、top_k，统一输入不得原样透传这些参数。

### 流式状态机与兼容差异

- Chat 按 SSE 空行解帧，拼接 delta.content。工具按 choice 与 tool index 累积 id、名称及 arguments。允许用量尾帧 choices 为空。要求明确 finish_reason 与结束标记 `[DONE]`。仅有文本后 EOF 记截断。
- Responses 按 output_index、item_id 和 content_index 关联 [类型化事件](https://developers.openai.com/api/docs/guides/streaming-responses)。output_text.delta 追加，function_call_arguments.delta 拼装。单块 done 只结束当前项。以 response.completed 和最终 output 核对，禁止重复追加终帧全文。response.failed、response.incomplete、error 结束失败。
- Messages 按 [message_start、content_block_start/delta/stop、message_delta、message_stop](https://platform.claude.com/docs/en/build-with-claude/streaming) 推进。按 index 分块，text_delta 和 input_json_delta 分离。message_delta 的累计用量取最新值。允许 ping，遇 error 终止。缺块结束或缺 message_stop 按中断处理。
- [DeepSeek 思考模式](https://api-docs.deepseek.com/guides/thinking_mode/)在兼容 Chat 的请求中显式设置 `{"thinking":{"type":"disabled"}}` 或 `{"thinking":{"type":"enabled"},"reasoning_effort":"high"}`，按已验证的模型选择参数。默认关闭。开启且请求携带 tools 时，续接须原样带回该序列所有先前 assistant 消息的 reasoning_content，包括未调用工具的轮次。未带 tools 时无须回传。流式 delta.reasoning_content 单独累积，禁止拼入展示文本。
- 每个执行新建独立供应商会话。必要的历史问答作为有边界的背景材料传入，不能伪装成缺少续接数据的旧 assistant 消息。仅 BC04 可按执行、绑定及不透明引用读取续接数据，执行结束、撤销或超时即释放。缺失必需材料时终止本组合，禁止现场切换协议、删除必填项重试或改用其他模型。
- 仅当协议完整结束、工具请求结构完整且授权通过才执行。流内 unknown 可选元数据可跳过。若影响文本、工具或终态解释则报协议失败。任一供应商用量缺失存 NULL，不按零计。细分项不得叠加到已包含它的总数。

## 4. 离线适配样例与断言

以下为截取关键字段的合成样例。每条测试固定 run_id 和独立 invocation_id。真实发送由本地模拟服务器代替。

| 协议 | 普通与推理输入 | 工具往返 | 中断反例、用量断言 |
| --- | --- | --- | --- |
| Chat | `{"model":"chat-test","messages":[{"role":"user","content":"整理标题"}],"reasoning_effort":"medium"}`。返回 message.content 为“摘要”，finish_reason 为 stop | call_1 的 search 参数分两帧，拼成 `{"q":"科技"}`，验证后只调用一次，下一条 tool 消息带 call_1 | 在结束标记前断流不完成。正常尾帧 usage 为 80/12，写一条调用，缺尾帧不补猜。 |
| Responses | `{"model":"resp-test","input":"整理标题","reasoning":{"effort":"medium"},"store":false}`。首项为推理项，第二项输出“摘要” | 工具项 id 为 fc_1，call_id 为 call_2，回传 `{"type":"function_call_output","call_id":"call_2","output":"[]"}` | output_text.done 后断流不成功。完成事件 usage 为 90/20，内部推理明细包含在输出总量内。 |
| Messages | `{"model":"msg-test","max_tokens":1024,"thinking":{"type":"adaptive"},"messages":[{"role":"user","content":"整理标题"}]}`。跳过内部块，展示 text | tool_use.id 为 tool_3，工具结果块引用 tool_3。分片 JSON 完成前禁止执行 | 200 后 error 或缺 message_stop 不成功。输入 70、输出累计 4 后 11，最终记录 70/11。 |

普通成功响应按以下字段构造本地夹具。测试只断言适配器读取的字段，模拟服务再按对应厂商的响应格式补齐信封。三个结果都只展示“摘要”一次。

```json
{
  "chat": {
    "choices": [{"index": 0, "message": {"role": "assistant", "content": "摘要"}, "finish_reason": "stop"}],
    "usage": {"prompt_tokens": 80, "completion_tokens": 12, "total_tokens": 92}
  },
  "responses": {
    "status": "completed",
    "output": [
      {"type": "reasoning", "id": "rs_1", "summary": [], "encrypted_content": "opaque-test"},
      {"type": "message", "role": "assistant", "content": [{"type": "output_text", "text": "摘要"}]}
    ],
    "usage": {"input_tokens": 90, "output_tokens": 20, "output_tokens_details": {"reasoning_tokens": 8}}
  },
  "messages": {
    "type": "message", "role": "assistant",
    "content": [{"type": "text", "text": "摘要"}], "stop_reason": "end_turn",
    "usage": {"input_tokens": 70, "output_tokens": 11}
  }
}
```

DeepSeek 增加三次请求的连续测试。第一个响应发起检索，第二个返回普通文本，第三次带工具定义继续。用合成标记核对第三次输入完整保留前两次所需字段，客户端帧、历史、日志、追踪均无标记。删去第二次的必要数据应在发出前失败。模拟协议错误 400 后核对请求计数不再增长。

## 5. 失败与计量

按 [OpenAI 错误分类](https://developers.openai.com/api/docs/guides/error-codes)及 [Anthropic 错误分类](https://platform.claude.com/docs/en/api/errors)结合状态、供应商类型和本地证据。401/403 区分密钥与当前组合权限。404 核对端点及上游模型。429 先区分账单限制和临时限流。明确过载如 529 可归暂时不可用。拒绝、长度耗尽、配置不支持、传输中断分别保留。余额不足不能代替系统额度耗尽。

模型调用必须先保留发送依据，按[一次发送](01-事务管理与并发控制.md)记录实际发出。输出失败、响应超时、中止仍结算已发请求。工具执行、流式片段和补写不重复计数。每次新推理重新申请 invocation_id。适配器不自动重试。只有 BC03 可以对明确临时失败的本期按期限安排新尝试，会话任务失败后由用户主动发起新一轮提问。
