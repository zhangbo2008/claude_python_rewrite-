# Mini Claude Code 核心流程图

```mermaid
flowchart TD
    ENTRY["用户输入"] --> REPL{"REPL / One-shot"}
    REPL --> AGENT["Agent.chat()"]

    AGENT --> MCP_INIT["MCP 懒初始化"]
    MCP_INIT --> BACKEND{"后端选择"}
    BACKEND -->|Anthropic| A_LOOP
    BACKEND -->|OpenAI| O_LOOP

    subgraph A_LOOP["Anthropic 主循环"]
        A1["追加 user msg"] --> A2["Memory Prefetch 异步启动"]
        A2 --> A3["4层压缩管线"]
        A3 --> A4["消费 Memory Prefetch"]
        A4 --> A5["流式 Anthropic API ⚡流中提前执行安全工具"]
        A5 --> A6{"model 返回 tool_use?"}
        A6 -->|否| A7["打印 cost → 结束"]
        A6 -->|是| A8["权限检查 + 确认危险操作"]
        A8 --> A9["执行工具 → 大结果持久化"]
        A9 --> A10["追加 tool_results"]
        A10 --> A11["check_and_compact"]
        A11 --> A3
    end

    subgraph O_LOOP["OpenAI 主循环"]
        O1["追加 user msg"] --> O2["Memory Prefetch"]
        O2 --> O3["4层压缩管线"]
        O3 --> O4["流式 OpenAI API"]
        O4 --> O5{"model 返回 tool_calls?"}
        O5 -->|否| O6["打印 cost → 结束"]
        O5 -->|是| O7["权限检查 → 分批并行/顺序执行"]
        O7 --> O8["追加 tool results"]
        O8 --> O9["check_and_compact"]
        O9 --> O3
    end

    A8 --> PERM
    O7 --> PERM

    subgraph PERM["权限系统"]
        P1{"bypassPermissions?"} -->|是| P_ALLOW["直接 allow"]
        P1 -->|否| P2{"settings.json deny/allow 规则?"}
        P2 -->|deny| P_DENY["deny"]
        P2 -->|allow| P_ALLOW
        P2 -->|无匹配| P3{"READ 工具 / acceptEdits / plan模式?"}
        P3 -->|安全| P_ALLOW
        P3 -->|危险操作| P_CONFIRM["用户确认"]
    end

    A9 --> TOOL_EXEC
    O8 --> TOOL_EXEC

    subgraph TOOL_EXEC["工具路由"]
        TE{"工具类型?"}
        TE -->|read/write/edit/list/grep/shell/web_fetch| TE_LOCAL["本地 execute_tool"]
        TE -->|agent| TE_SUB["创建子 Agent → run_once"]
        TE -->|skill| TE_SKILL{"inline / fork?"}
        TE_SKILL -->|inline| TE_INLINE["解析 prompt → chat"]
        TE_SKILL -->|fork| TE_FORK["spawn 子 Agent"]
        TE -->|enter/exit_plan_mode| TE_PLAN["Plan Mode 处理"]
        TE -->|mcp__xxx| TE_MCP["MCP 路由到外部服务器"]
    end

    subgraph COMPRESS["4层压缩管线"]
        C1["T1: 截断大结果 >50%利用率"] --> C2["T2: 替换旧工具结果 >60%"]
        C2 --> C3["T3: 清除旧结果 空闲>5min"]
        C3 --> C4["T4: LLM摘要压缩 >85%"]
    end

    subgraph PLAN_FLOW["Plan Mode 流程"]
        PL1["enter_plan_mode → 只读 + 指定plan文件"] --> PL2["模型探索代码 + 写计划"]
        PL2 --> PL3["exit_plan_mode → 读取计划"]
        PL3 --> PL4{"用户审批"}
        PL4 -->|clear-and-execute| PL5["清历史 + acceptEdits"]
        PL4 -->|execute| PL6["保历史 + acceptEdits"]
        PL4 -->|manual-execute| PL7["保历史 + 原模式"]
        PL4 -->|keep-planning| PL2
    end

    subgraph MEMORY["记忆系统"]
        ME1["用户输入 → Memory Prefetch 异步"] --> ME2["sideQuery LLM 选最多5条相关记忆"]
        ME2 --> ME3["注入到 user message 末尾"]
    end

    subgraph PROMPT["System Prompt 构建"]
        SP["模板 + 10个变量插值<br/>cwd/date/platform/shell/git<br/>CLAUDE.md/rules/memory/skills/agents/deferred"]
    end

    subgraph SESSION["Session 持久化"]
        SE["自动保存 → ~/.mini-claude/sessions/{id}.json"]
    end

    A3 --> COMPRESS
    O3 --> COMPRESS
    A11 --> COMPRESS
    O9 --> COMPRESS

    A7 --> SESSION
    O6 --> SESSION