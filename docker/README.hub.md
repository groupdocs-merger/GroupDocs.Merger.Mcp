# GroupDocs.Merger MCP Server

**[Product page](https://products.groupdocs.com/merger/mcp/)** · [Documentation](https://docs.groupdocs.com/merger/mcp/) · [Source](https://github.com/groupdocs-merger/GroupDocs.Merger.Mcp)

MCP server that exposes [GroupDocs.Merger](https://products.groupdocs.com/merger) as AI-callable tools for Claude, Cursor, GitHub Copilot, and other MCP agents.

## Quick start

```bash
docker run --rm -i \
  -v $(pwd)/documents:/data \
  groupdocs/merger-net-mcp:latest
```

## Use with Claude Desktop

```json
{
  "mcpServers": {
    "groupdocs-merger": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "-v", "/path/to/documents:/data", "groupdocs/merger-net-mcp:latest"]
    }
  }
}
```

## Tools

- **Merge** — Merges 2–4 documents into a single file and saves the result to storage
- **Split** — Splits a document by extracting specific pages, saving each as an individual file
- **GetDocumentInfo** — Returns the file type, page count, size, and per-page dimensions of a document as JSON (without modifying it)

## Tags & environment

- Tags: `latest` + an immutable version tag per release matching NuGet (e.g. `26.12.1`).
  Platforms: `linux/amd64`, `linux/arm64`. Also on GHCR: `ghcr.io/groupdocs-merger/merger-net-mcp`.
- `GROUPDOCS_MCP_STORAGE_PATH` (default `/data`), `GROUPDOCS_MCP_OUTPUT_PATH` (optional),
  `GROUPDOCS_LICENSE_PATH` — mount your license and point at it to leave evaluation mode
  (see the Licensing section in the GitHub README for the exact evaluation limits).

Full docs, one-click installs for other clients, and licensing details:
**https://github.com/groupdocs-merger/GroupDocs.Merger.Mcp**
