---
"@langchain/mcp-adapters": patch
---

Query servers concurrently in `listResources()` and `listResourceTemplates()`, so they take as long as the slowest server instead of the sum of all servers.
