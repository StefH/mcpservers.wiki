# mcpserver.interceptor
A Stdio MCP server as dotnet tool (or dnx) which can be used as an interceptor for another MCP server.
All tool calls requests and responses are logged to file.

## `dotnet tool`

### Installation
``` cmd
dotnet tool install --global mcpserver.interceptor
```

## Usage

### Start

The next command will start the interceptor which will forward all requests to the `mcpserver.everything.stdio` server.
``` ps
dnx mcpserver.interceptor --yes --serverName=Everything --command=dnx mcpserver.everything.stdio@0.7.0-preview-01 --yes
```