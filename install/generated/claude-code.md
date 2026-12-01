# Claude Code

```bash
claude mcp add groupdocs-merger -- dnx GroupDocs.Merger.Mcp --yes
```

With storage folder and license:

```bash
claude mcp add groupdocs-merger -e GROUPDOCS_MCP_STORAGE_PATH=/path/to/documents -e GROUPDOCS_LICENSE_PATH=/path/to/GroupDocs.Total.lic -- dnx GroupDocs.Merger.Mcp --yes
```

Pin a version by replacing `GroupDocs.Merger.Mcp` with `GroupDocs.Merger.Mcp@26.12.0`.
