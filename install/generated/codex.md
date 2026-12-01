# Codex CLI (OpenAI)

```bash
codex mcp add groupdocs-merger -- dnx GroupDocs.Merger.Mcp --yes
```

Or add to `~/.codex/config.toml`:

```toml
[mcp_servers.groupdocs-merger]
command = "dnx"
args = ["GroupDocs.Merger.Mcp", "--yes"]

[mcp_servers.groupdocs-merger.env]
GROUPDOCS_MCP_STORAGE_PATH = "/path/to/documents"
GROUPDOCS_MCP_OUTPUT_PATH = "/path/to/documents"
GROUPDOCS_LICENSE_PATH = ""   # empty = evaluation mode; set to your GroupDocs.Total.lic to lift limits
```

Pin a version by replacing `GroupDocs.Merger.Mcp` with `GroupDocs.Merger.Mcp@26.12.0`.
