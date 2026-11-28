# 知识简报｜2026-11-28
## MCP Server 收到有效 Token，为什么仍不能直接拿去调第三方 API？

“令牌有效”不等于“对这个服务有效”。MCP Server 收到客户端令牌后，必须确认它是发给自己的；如果工具还要调用 GitHub、云盘等第三方服务，应另行取得绑定用户的第三方授权。把 MCP 令牌直接转交上游，既混淆了令牌受众，也让 MCP 的授权、审计与限流边界失效。

### 两段授权，两个令牌

MCP Server 在一条集成链路里扮演两个角色：对 MCP Client 是资源服务器；对第三方 API 是 OAuth 客户端。两段授权分别回答不同问题：客户端能否调用 MCP Server，以及 MCP Server 能否代表用户访问第三方服务。它们不能因为请求最后要到同一个工具，就共用一个令牌。

```mermaid
sequenceDiagram
    actor U as 用户
    participant C as MCP Client
    participant M as MCP Server
    participant A as 第三方授权服务器
    participant R as 第三方 API
    C->>M: MCP 请求 + 令牌 A（受众为 M）
    M->>M: 验证签发方、有效期、权限和受众
    alt MCP 令牌无效或受众不符
        M-->>C: 拒绝请求
    else 需要访问第三方服务，且用户尚未授权
        M-->>C: 请求打开安全授权页面
        C-->>U: 展示授权入口
        U->>A: 在浏览器中授权 M
        A-->>M: 返回授权码
        M->>A: 用授权码换取令牌 B
        M->>M: 将令牌 B 安全绑定到已认证用户
    end
    M->>R: 使用令牌 B 调用 API
    R-->>M: 第三方结果
    M-->>C: MCP 工具结果
```

MCP 授权规范要求客户端在授权和令牌请求中带上 `resource` 参数（资源指示器），服务器验证收到的令牌确实签发给自己。核心是受众约束：一个为服务 X 签发的令牌，即使签名正确、尚未过期，也不能因此被服务 Y 接受。规范还明确禁止令牌透传。[授权安全要求](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx)

### 上游访问应建立独立授权

如果 MCP 工具需要第三方 API 的权限，MCP Server 应作为独立 OAuth 客户端引导用户直接授权服务器，并在服务器端保存、管理第三方令牌，同时将凭据与已认证的用户身份关联。MCP 的外部授权与客户端到 MCP Server 的授权相互独立；第三方凭据不应经过 MCP Client 或进入模型上下文。规范将 URL mode elicitation 列作此类安全授权流程的机制，并要求在可能时用 MCP 授权凭据中的用户标识（如 `sub`）绑定状态。[URL 模式授权规范](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/client/elicitation.mdx)

这使服务器能按用户隔离授权、撤销或更新上游凭据，并在审计时区分调用者。具体存储加密、令牌轮换和隔离方式仍需按部署环境设计；规范说明了边界和责任，不替实现选定存储产品。

### 两种容易混淆的风险

- **Token passthrough（令牌透传）**：服务器不校验令牌是否签发给自己，直接把 MCP 客户端的令牌转发给上游。受众不符可能让令牌跨服务复用，绕过服务自身的访问控制、流量限制和审计；规范要求拒绝未明确签发给 MCP Server 的令牌。
- **Confused deputy（混淆代理）**：常见于代理服务器把许多客户端接到同一个第三方 OAuth 客户端。若共享静态 client ID、允许动态客户端注册、第三方授权站复用 consent cookie，且服务器没有逐客户端取得同意，恶意客户端可能利用已有登录状态绕过本应针对它的同意步骤。MCP 2026-07-28 版本已弃用动态客户端注册；仍支持它的代理实现仍须处理这类旧路径，尤其要逐客户端呈现并记录同意。[安全最佳实践](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/docs/2026-07-28/tutorials/security/security_best_practices.mdx)

两者不是同一个漏洞：令牌透传发生在令牌被错误接受或跨边界传递；混淆代理发生在 OAuth 代理对“谁同意了什么”绑定不正确。把 MCP 令牌换成服务端长期共享密钥也不是自动解决方案，仍要明确用户身份、权限范围、隔离与审计。

### 可以怎样验收实现

以下是依据规范整理的检查项，并非本篇已运行的集成测试：

1. 分别提交签发方错误、已过期、权限不足及受众指向其他 API 的 MCP 令牌，确认服务器拒绝且不触发上游请求。
2. 抓取 MCP Server 到第三方 API 的出站认证信息，确认没有复用客户端传入的令牌；两段令牌的签发方、受众和生命周期可区分。
3. 用两个不同用户完成第三方授权，确认令牌按用户隔离；用户 A 的工具调用不能使用用户 B 的授权。
4. 对授权拒绝、取消、回调错误和令牌失效分别检查状态处理，不返回凭据到 MCP Client。
5. 若代理仍兼容动态客户端注册，使用已存在的第三方登录会话检查新客户端是否仍获得清晰、独立的同意，并验证回调状态与客户端身份绑定。

### 来源

- MCP 项目组，[Authorization Security Considerations（2026-07-28）](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx)，访问日期：2026-11-28。
- MCP 项目组，[Elicitation（2026-07-28）](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/client/elicitation.mdx)，访问日期：2026-11-28。
- MCP 项目组，[Security Best Practices（2026-07-28）](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/docs/2026-07-28/tutorials/security/security_best_practices.mdx)，访问日期：2026-11-28。
