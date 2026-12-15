# 15.5.4 HTTP 接口与流式通信

[返回设计流程](../../00-设计流程.md) · [工程设计导航](../01-技术选型.md) · [15.5.3 可靠消息与幂等处理](03-可靠消息与幂等处理.md) · [15.5.5 Agent 执行与模型接入](05-Agent执行与模型接入.md)

[OpenAPI 3.1](../../04-架构设计/03-接口与数据契约/contracts/openapi.yaml) 定义报文和状态码，[接口规范](../../04-架构设计/03-接口与数据契约/03-通用接口规范.md)定义跨字段规则。模块内 `interfaces/httpapi` 负责传输。服务端的内部命令、核实入口、计量和调度不生成公网路由。本文末附完整注册清单。

## 1. 请求管线

```mermaid
flowchart LR
    C["Caddy HTTPS"] --> R["Chi 路由与 operationId"]
    R --> G["报文限制及身份核验"]
    G --> V["严格解码与输入转换"]
    V --> A["应用用例与归属判断"]
    A --> T["安全投影和活动判定"]
    T --> O["JSON、空响应或 SSE"]
```

装配时每条路由登记 method、pattern、operationId、访问级别、活动资格和处理函数。CI 从根契约展开相对引用核对。请求生成独立 traceId，统一处理 panic 和超时。先限制报文和读取时间，再解码。中间件保留原 ResponseWriter 的 Flush 或 Unwrap 能力。普通响应序列化完成后再写头。流式入口单独处理。

- 入口前缀 `/api/v1`。路径标识仅解码一次，必须是一个编码段。逐键检查单值重复和数组重复键。严格校验未知属性、重复 JSON 键、尾随值、枚举、oneOf、必填、非空白、时间和可空性。普通 Go 零值、单独的 DisallowUnknownFields 都不足以覆盖这些语义。
- PATCH 记录字段是否出现及是否为 null。省略保留，avatarId 的 null 清空，intervalSeconds 的 null 恢复默认。禁止空补丁及其他未声明的 null。集合整体替换，顺序去重例外见 BC01。
- PUBLIC 不使用现有登录授予额外权力。OPTIONAL 只有未传凭据才当游客，失效返回 401。USER、ADMIN 经 BC05 核对会话，管理员路径另验角色。进入用例后仍按当前身份、归属和业务版本核对。活动规则见 [15.5.6 身份认证与凭据保护](06-身份认证与凭据保护.md)。
- [错误与恢复](../../04-架构设计/03-接口与数据契约/05-错误处理与幂等机制.md)按操作选码，ApiError 仅有安全字段。参数错误通常 400，业务拒绝 422，状态或版本冲突 409。私人资源不可访问按契约 404。401 返回适用的认证挑战。受理成功的 202 只表明提交完成。若无法确认已提交的动作，按专用进度或 503 OUTCOME_UNKNOWN、retryable=false 处理。禁止中间件统一重放。
- 每项写操作绑定 `x-recovery`。请求限流、资源过载、内部故障只使用该操作声明的响应。204 和 304 严禁正文。数据库不可用不能退回空集合。

## 2. 可重复读取

`GET /sources/{sourceId}/feeds/{date}` 与 `GET /news/items/{itemId}` 为 public, no-cache。每次先查可见性，再对确定性编码后的完整响应计算强 ETag，涵盖来源展示和正文状态。若启用变体编码分别验证，首版这两条路径关闭代理改写。If-None-Match 命中则 304。已失效条目优先 410。其他响应与所有失败统一 no-store。

列表页大小默认 20，可在 1–100 调整。用版本化、经认证加密的游标保存查询类型、账号或游客范围、规范化条件摘要、排序依据、结果版本和最后一项排序元组。相同过滤和排序下只改页长有效。先核资再验游标，损坏或条件错配 400 INVALID_CURSOR，结果无法接续 409 CURSOR_INVALIDATED。终页 nextCursor 为 null。

| 分页读取 | 键集条件与版本依据 |
| --- | --- |
| 搜索 | 全词标题优先（仅正文除外）、有效来源次序、日期降序、位置及条目 ID。以同一只读快照中按序命中的键流计算 SHA-256，规范化编码带长度。无需读取全部原文到 Go。 |
| 会话 | updated_at 降序、conversation_id 升序，排除已删会话。 |
| 简报与订阅 | created_at 降序、各自 ID 升序，过滤已删或已取消。 |
| 记忆 | memory_id 升序，仅当前账号。 |

首版个人列表同样计算有序键摘要，结果投影和排序键来自同一事务。按各列方向生成严格晚于页尾的字典序条件，多取一条判断是否有下一页。大结果集须测摘要开销，优化成变更版本时仍须保持原失效语义。

## 3. 执行进度与断线窗口

依据 [SSE 和设备消息契约](../../04-架构设计/03-接口与数据契约/07-流式事件与推送消息契约.md)与 [AgentEvent](../../04-架构设计/03-接口与数据契约/contracts/events/agent-events.schema.json)。业务提交后先可读再广播。按 run_id 串行发布，进度从 0 起，每个可见增量加一，批量提交时快照停在该批末尾。进程内每执行最多保留最近 128 帧且不超过 256 KiB，单订阅者队列 32 帧，按字节另限 64 KiB。均为待压测初值。

1. `streamRun` 核验 Bearer 及原执行访问资格，解析 Last-Event-ID 优先于 after，均缺为 0。非法值返回 400。先注册临时订阅，再读权威进度 W 和状态，防止两次读取之间丢帧。握手失败注销订阅。
2. 请求版本大于 W 返回 409 VERSION_CONFLICT 和 currentVersion。等于 W 且终态返回 204。其他情况提交 200 text/event-stream，先补已知连续增量，合并暂存、过滤重复后转实时。
3. 每次输出前核对当前会话与资源资格，撤销时立即关闭，禁止再发控制帧。输出用一个 goroutine，基于 [ResponseController](https://pkg.go.dev/net/http#ResponseController) 设置单帧写期限并 Flush。每 15 秒注释心跳，不占序号、不续期。心跳时重核权限和持久版本，发现漏发布也能重新同步。
4. 缺口、溢出、进程重启后没有足够历史时，在仍有权读取且连接可写的前提下发 run.resync 并关闭。独立的溢出标记不能排入已满队列。写失败直接关闭。客户端调用 getRun，再用快照版本订阅。关闭连接只注销订阅，不取消执行。

| 事件 | 发布依据 |
| --- | --- |
| `run.started` | 本次启动已提交 |
| `step.started`、`step.completed` | 已保存可见步骤及其结束摘要 |
| `reference.added` | 有实际材料支持的独立引用 |
| `answer.delta` | 仅新增文本，禁止发送未提交的供应商片段 |
| `action.proposed` | 已存卡片及版本，未取得授权 |
| `digest.created` | 正式简报和必要关联已提交 |
| `run.completed` | 完整业务结论，包括允许的无成果结论 |
| `run.failed` | FAILED 或 LIMIT_EXCEEDED，附安全原因 |
| `run.stopped` | 已提交停止 |
| `run.resync` | 仅控制信号，无 id、sequence，不能用 currentVersion 推进本地游标 |

```go
// data 是经对应 Schema 校验的单行 JSON，事件名只取契约常量。
func writeFrame(w http.ResponseWriter, kind string, sequence *int64, data []byte) error {
    ctl := http.NewResponseController(w)
    if err := ctl.SetWriteDeadline(time.Now().Add(3 * time.Second)); err != nil {
        return err
    }
    defer ctl.SetWriteDeadline(time.Time{})
    if sequence != nil {
        if _, err := fmt.Fprintf(w, "id: %d\n", *sequence); err != nil {
            return err
        }
    }
    if _, err := fmt.Fprintf(w, "event: %s\ndata: %s\n\n", kind, data); err != nil {
        return err
    }
    return ctl.Flush()
}
```

握手和后续输出都需验证代理路径的实时性。设备消息是独立的推送契约，四种类型各有开关两种表示，见[FCM 交付](03-可靠消息与幂等处理.md)。

## 4. 路由验收清单

下表的 ★ 对应 `x-user-activity: true`，仅指可能计入主动活动。其余为 false。组合用例和内部依赖按 OpenAPI 原值列出。关联接收者见[用例实现索引](../02-Go工程结构.md)。注册顺序须避免动态段遮蔽静态路径。

### BC01-资讯 · 11 个操作

[news 路径定义](../../04-架构设计/03-接口与数据契约/contracts/paths/news.yaml)

| operationId | 方法和相对路径 | 本地用例及内部依赖 | 访问及活动 | 允许的状态码 |
| --- | --- | --- | --- | --- |
| `getSourceCatalog` | `GET /sources` | QRY02 | OPTIONAL | 200 400 401 500 503 |
| `getLatestFeeds` | `GET /feeds/latest` | QRY03 | PUBLIC | 200 400 500 503 |
| `getHistoricalFeed` | `GET /sources/{sourceId}/feeds/{date}` | QRY04 | PUBLIC | 200 304 400 404 500 503 |
| `getNewsItem` | `GET /news/items/{itemId}` | QRY05 | PUBLIC | 200 304 400 404 410 500 503 |
| `searchNews` | `GET /news/search` | QRY06 | OPTIONAL ★ | 200 400 401 409 500 503 |
| `setSourceOrder` | `PUT /me/source-order` | CMD08 | USER ★ | 204 400 401 409 422 500 503 |
| `setSourcePreference` | `PUT /me/source-preferences/{sourceId}` | CMD09、CMD10 | USER ★ | 204 400 401 404 409 422 500 503 |
| `listManagedSources` | `GET /admin/sources` | QRY01 | ADMIN | 200 400 401 403 500 503 |
| `registerSource` | `POST /admin/sources` | CMD01 | ADMIN ★ | 201 400 401 403 409 422 500 503 |
| `updateSource` | `PATCH /admin/sources/{sourceId}` | CMD02 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `setSourceAvailability` | `PUT /admin/sources/{sourceId}/availability` | CMD03、CMD04 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |

### BC02-智能助手 · 30 个操作

[agent 路径定义](../../04-架构设计/03-接口与数据契约/contracts/paths/agent.yaml)

| operationId | 方法和相对路径 | 本地用例及内部依赖 | 访问及活动 | 允许的状态码 |
| --- | --- | --- | --- | --- |
| `listConversations` | `GET /conversations` | QRY01 | USER | 200 400 401 409 500 503 |
| `startConversation` | `POST /conversations` | CMD01、CMD05 | USER ★ | 202 400 401 409 422 500 503 |
| `getConversation` | `GET /conversations/{conversationId}` | QRY02 | USER ★ | 200 400 401 404 500 503 |
| `renameConversation` | `PATCH /conversations/{conversationId}` | CMD02 | USER ★ | 204 400 401 404 409 422 500 503 |
| `deleteConversation` | `DELETE /conversations/{conversationId}` | CMD03 | USER ★ | 204 400 401 404 409 422 500 503 |
| `setConversationModel` | `PUT /conversations/{conversationId}/model` | CMD04 | USER ★ | 204 400 401 404 409 422 500 503 |
| `submitQuestion` | `POST /conversations/{conversationId}/messages` | CMD05 | USER ★ | 202 400 401 404 409 422 500 503 |
| `regenerateAnswer` | `POST /conversations/{conversationId}/turns/{turnId}/regenerate` | CMD07 | USER ★ | 202 400 401 404 409 422 500 503 |
| `selectAnswer` | `PUT /conversations/{conversationId}/turns/{turnId}/selection` | CMD08 | USER ★ | 204 400 401 404 409 422 500 503 |
| `getAnswer` | `GET /conversations/{conversationId}/turns/{turnId}/answers/{answerId}` | QRY03 | USER ★ | 200 400 401 404 500 503 |
| `getAnswerReferences` | `GET /conversations/{conversationId}/turns/{turnId}/answers/{answerId}/references` | QRY05 | USER | 200 400 401 404 500 503 |
| `getRun` | `GET /runs/{runId}` | QRY04 | USER | 200 400 401 404 500 503 |
| `streamRun` | `GET /runs/{runId}/events` | QRY04 | USER | 200 204 400 401 404 409 500 503 |
| `stopRun` | `POST /runs/{runId}/stop` | CMD06 | USER ★ | 200 400 401 404 409 422 500 503 |
| `generateDigest` | `POST /digests` | CMD09 | USER ★ | 202 400 401 409 422 500 503 |
| `listDigests` | `GET /digests` | QRY06 | USER | 200 400 401 409 500 503 |
| `getDigest` | `GET /digests/{digestId}` | QRY07 | USER ★ | 200 400 401 404 500 503 |
| `deleteDigest` | `DELETE /digests/{digestId}` | CMD11 | USER ★ | 204 400 401 404 409 422 500 503 |
| `getDigestReferences` | `GET /digests/{digestId}/references` | QRY05 | USER | 200 400 401 404 500 503 |
| `listMemories` | `GET /me/memories` | QRY08 | USER | 200 400 401 409 500 503 |
| `createMemory` | `POST /me/memories` | CMD12 | USER ★ | 201 400 401 409 422 500 503 |
| `updateMemory` | `PUT /me/memories/{memoryId}` | CMD13 | USER ★ | 200 400 401 404 409 422 500 503 |
| `deleteMemory` | `DELETE /me/memories/{memoryId}` | CMD14 | USER ★ | 204 400 401 404 409 422 500 503 |
| `getAssistantPreferences` | `GET /me/assistant-preferences` | QRY09 | USER | 200 400 401 500 503 |
| `updateAssistantPreferences` | `PATCH /me/assistant-preferences` | CMD15 | USER ★ | 204 400 401 409 422 500 503 |
| `getAction` | `GET /actions/{actionId}` | QRY10 | USER | 200 400 401 404 500 503 |
| `reviseAction` | `PATCH /actions/{actionId}` | CMD17 | USER ★ | 200 400 401 404 409 410 422 500 503 |
| `getActionResult` | `GET /actions/{actionId}/result` | QRY11 | USER | 200 400 401 404 500 503 |
| `confirmAction` | `POST /actions/{actionId}/confirm` | CMD18 | USER ★ | 200 202 400 401 404 409 410 422 500 503 |
| `cancelAction` | `POST /actions/{actionId}/cancel` | CMD19 | USER ★ | 200 400 401 404 409 410 422 500 503 |

### BC03-简报订阅 · 6 个操作

[subscription 路径定义](../../04-架构设计/03-接口与数据契约/contracts/paths/subscription.yaml)

| operationId | 方法和相对路径 | 本地用例及内部依赖 | 访问及活动 | 允许的状态码 |
| --- | --- | --- | --- | --- |
| `listTemplates` | `GET /subscription-templates` | QRY01 | USER | 200 400 401 500 503 |
| `listSubscriptions` | `GET /subscriptions` | QRY02 | USER | 200 400 401 409 500 503 |
| `createSubscription` | `POST /subscriptions` | CMD01 | USER ★ | 201 400 401 409 422 500 503 |
| `getSubscription` | `GET /subscriptions/{subscriptionId}` | QRY03 | USER | 200 400 401 404 500 503 |
| `cancelSubscription` | `DELETE /subscriptions/{subscriptionId}` | CMD02 | USER ★ | 200 400 401 404 409 422 500 503 |
| `getSubscriptionResult` | `GET /subscription-actions/{actionId}` | QRY05 | USER | 200 400 401 404 500 503 |

### BC04-模型管理 · 48 个操作

[model 路径定义](../../04-架构设计/03-接口与数据契约/contracts/paths/model.yaml)

| operationId | 方法和相对路径 | 本地用例及内部依赖 | 访问及活动 | 允许的状态码 |
| --- | --- | --- | --- | --- |
| `getModelCatalog` | `GET /models` | QRY01 | USER | 200 400 401 500 503 |
| `listSelectableModels` | `GET /model-configurations` | QRY03 | USER | 200 400 401 500 503 |
| `getDefaultModel` | `GET /me/default-model` | QRY05 | USER | 200 400 401 500 503 |
| `setDefaultModel` | `PUT /me/default-model` | CMD17 | USER ★ | 204 400 401 409 422 500 503 |
| `clearDefaultModel` | `DELETE /me/default-model` | CMD17 | USER ★ | 204 400 401 409 422 500 503 |
| `getMyQuota` | `GET /me/model-quota` | QRY07 | USER | 200 400 401 500 503 |
| `getManagedModelCatalog` | `GET /admin/models` | QRY01 | ADMIN | 200 400 401 403 500 503 |
| `registerModel` | `POST /admin/models` | CMD05 | ADMIN ★ | 201 400 401 403 409 422 500 503 |
| `registerProvider` | `POST /admin/providers` | CMD01 | ADMIN ★ | 201 400 401 403 409 422 500 503 |
| `updateProvider` | `PATCH /admin/providers/{providerId}` | CMD02 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `setProviderAvailability` | `PUT /admin/providers/{providerId}/availability` | CMD03、CMD04 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `updateModel` | `PATCH /admin/models/{modelId}` | CMD06 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `setModelAvailability` | `PUT /admin/models/{modelId}/availability` | CMD07、CMD08 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `setSystemDefault` | `PUT /admin/default-model` | CMD12 | ADMIN ★ | 204 400 401 403 409 422 500 503 |
| `setGlobalQuota` | `PUT /admin/model-quota` | CMD13 | ADMIN ★ | 204 400 401 403 409 422 500 503 |
| `getGlobalQuota` | `GET /admin/model-quota` | QRY07 | ADMIN | 200 400 401 403 500 503 |
| `getAccountQuota` | `GET /admin/accounts/{accountId}/model-quota` | QRY07 | ADMIN | 200 400 401 403 404 500 503 |
| `setAccountQuota` | `PUT /admin/accounts/{accountId}/model-quota` | CMD13 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `clearAccountQuota` | `DELETE /admin/accounts/{accountId}/model-quota` | CMD13 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `listPersonalConfigurations` | `GET /me/model-configurations` | QRY04 | USER | 200 400 401 500 503 |
| `createPersonalConfiguration` | `POST /me/model-configurations` | CMD14 | USER ★ | 201 400 401 409 422 500 503 |
| `updatePersonalConfiguration` | `PATCH /me/model-configurations/{configurationId}` | CMD15 | USER ★ | 204 400 401 404 409 422 500 503 |
| `removePersonalConfiguration` | `DELETE /me/model-configurations/{configurationId}` | CMD16 | USER ★ | 204 400 401 404 409 422 500 503 |
| `testPersonalConfiguration` | `POST /me/model-configurations/test` | CMD22 | USER ★ | 200 400 401 409 422 500 503 |
| `listPersonalCredentials` | `GET /me/model-credentials` | QRY08 | USER | 200 400 401 500 503 |
| `createPersonalCredential` | `POST /me/model-credentials` | CMD19 | USER ★ | 201 400 401 409 422 500 503 |
| `replacePersonalKey` | `PUT /me/model-credentials/{credentialId}/key` | CMD20 | USER ★ | 204 400 401 404 409 422 500 503 |
| `renamePersonalCredential` | `PATCH /me/model-credentials/{credentialId}` | CMD27 | USER ★ | 204 400 401 404 409 422 500 503 |
| `removePersonalCredential` | `DELETE /me/model-credentials/{credentialId}` | CMD21 | USER ★ | 204 400 401 404 409 422 500 503 |
| `authorizePersonalEndpoint` | `PUT /me/model-credentials/{credentialId}/endpoint-consent` | CMD28 | USER ★ | 204 400 401 404 409 422 500 503 |
| `setPersonalConfigurationAvailability` | `PUT /me/model-configurations/{configurationId}/availability` | CMD11、CMD26 | USER ★ | 204 400 401 404 409 422 500 503 |
| `getPersonalConfigurationImpact` | `GET /me/model-configurations/{configurationId}/removal-impact` | CMD16 ＋ BC03-QRY04 | USER | 200 400 401 404 500 503 |
| `setPersonalCredentialAvailability` | `PUT /me/model-credentials/{credentialId}/availability` | CMD23、CMD24 | USER ★ | 204 400 401 404 409 422 500 503 |
| `getPersonalCredentialImpact` | `GET /me/model-credentials/{credentialId}/removal-impact` | CMD21 ＋ BC03-QRY04 | USER | 200 400 401 404 500 503 |
| `listSystemConfigurations` | `GET /admin/model-configurations` | QRY02 | ADMIN | 200 400 401 403 500 503 |
| `createSystemConfiguration` | `POST /admin/model-configurations` | CMD09 | ADMIN ★ | 201 400 401 403 409 422 500 503 |
| `updateSystemConfiguration` | `PATCH /admin/model-configurations/{configurationId}` | CMD10 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `removeSystemConfiguration` | `DELETE /admin/model-configurations/{configurationId}` | CMD16 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `testSystemConfiguration` | `POST /admin/model-configurations/test` | CMD25 | ADMIN ★ | 200 400 401 403 409 422 500 503 |
| `listSystemCredentials` | `GET /admin/model-credentials` | QRY08 | ADMIN | 200 400 401 403 500 503 |
| `createSystemCredential` | `POST /admin/model-credentials` | CMD19 | ADMIN ★ | 201 400 401 403 409 422 500 503 |
| `replaceSystemKey` | `PUT /admin/model-credentials/{credentialId}/key` | CMD20 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `renameSystemCredential` | `PATCH /admin/model-credentials/{credentialId}` | CMD27 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `removeSystemCredential` | `DELETE /admin/model-credentials/{credentialId}` | CMD21 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `setSystemConfigurationAvailability` | `PUT /admin/model-configurations/{configurationId}/availability` | CMD11、CMD26 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `getSystemConfigurationImpact` | `GET /admin/model-configurations/{configurationId}/removal-impact` | CMD16 ＋ BC03-QRY04 | ADMIN | 200 400 401 403 404 500 503 |
| `setSystemCredentialAvailability` | `PUT /admin/model-credentials/{credentialId}/availability` | CMD23、CMD24 | ADMIN ★ | 204 400 401 403 404 409 422 500 503 |
| `getSystemCredentialImpact` | `GET /admin/model-credentials/{credentialId}/removal-impact` | CMD21 ＋ BC03-QRY04 | ADMIN | 200 400 401 403 404 500 503 |

### BC05-身份与访问 · 10 个操作

[identity 路径定义](../../04-架构设计/03-接口与数据契约/contracts/paths/identity.yaml)

| operationId | 方法和相对路径 | 本地用例及内部依赖 | 访问及活动 | 允许的状态码 |
| --- | --- | --- | --- | --- |
| `requestEmailCode` | `POST /auth/verification-codes` | CMD06 | PUBLIC | 200 400 409 422 429 500 503 |
| `registerAccount` | `POST /auth/register` | CMD01 | PUBLIC | 201 400 409 422 500 503 |
| `signIn` | `POST /auth/login` | CMD02 | PUBLIC | 200 400 401 409 422 500 503 |
| `signOut` | `POST /auth/logout` | CMD03 | USER | 204 400 401 409 422 500 503 |
| `getCurrentIdentity` | `GET /auth/session` | QRY01 | USER | 200 400 401 500 503 |
| `getProfile` | `GET /me` | QRY01、QRY02 | USER ★ | 200 400 401 500 503 |
| `updateProfile` | `PATCH /me` | CMD04 | USER ★ | 204 400 401 409 422 500 503 |
| `closeAccount` | `DELETE /me` | CMD05 | USER | 204 400 401 409 422 500 503 |
| `changePassword` | `PUT /me/password` | CMD07 | USER ★ | 204 400 401 409 422 500 503 |
| `resetPassword` | `POST /auth/password-reset` | CMD08 | PUBLIC | 204 400 409 422 500 503 |

### BC06-通知 · 5 个操作

[notification 路径定义](../../04-架构设计/03-接口与数据契约/contracts/paths/notification.yaml)

| operationId | 方法和相对路径 | 本地用例及内部依赖 | 访问及活动 | 允许的状态码 |
| --- | --- | --- | --- | --- |
| `getNotificationPreferences` | `GET /me/notification-preferences` | QRY01 | USER | 200 400 401 500 503 |
| `updateNotificationPreferences` | `PATCH /me/notification-preferences` | CMD01 | USER ★ | 204 400 401 409 422 500 503 |
| `getDeviceStatus` | `GET /me/notification-device` | QRY02 | USER | 200 400 401 500 503 |
| `registerDevice` | `PUT /me/notification-device` | CMD02 | USER | 200 400 401 409 422 500 503 |
| `deactivateDevice` | `DELETE /me/notification-device` | CMD03 | USER | 204 400 401 409 422 500 503 |
