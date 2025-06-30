# 📦 Projects

## 1. ModelContextProtocolServer.Sse
Common framework for building a Sse MCP server.

### Usage
``` csharp
using ModelContextProtocolServer.Sse;

await SseServer.RunAsync(args);
```

## 2. ModelContextProtocolServer.Stdio
Common framework for building a Stdio MCP server.

### Usage
``` csharp
using ModelContextProtocolServer.Stdio;

await StdioServer.RunAsync(args);
```

## 3. ModelContextProtocolServer.Hybrid
Common framework for building a Sse _OR_ Stdio MCP server.

### Usage
``` csharp
using ModelContextProtocolServer.Hybrid;

await StdioServer.RunAsync(args);
```