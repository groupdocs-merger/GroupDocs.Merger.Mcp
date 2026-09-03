# Backlog & Known Issues

Running list of ideas, planned work, and known limitations for the
GroupDocs.Merger MCP server. Grouped by topic. Terse on purpose — each line is
a ticket, not an essay. `[ ]` = open, `[x]` = shipped (kept for context).

**Current surface (26.9.0):** `merge`, `split`, `get_document_info`.

---

## Confirmed defects — external audit, 2026-08-16

Source: black-box test round against `ghcr.io/groupdocs-merger/merger-net-mcp:latest`
(26.7.2, licensed), 46 family-wide defects reported and all 46 independently reproduced with
control calls. A later validation round found **zero false positives**.

`S#` = shared core (`GroupDocs.Mcp.Core`) · `M#` = this repo · `P#` = GroupDocs.Merger library

**Verdict: correctness is excellent** — page math exact (2 files → 4 pages, 3 → 6, landscape
preserved at 841×595), no data loss, collisions dedup safely to `<name> (1).pdf`. Two
cosmetic-but-confusing message/doc mismatches plus the shared core items.

### Shared core — fixed once in `GroupDocs.Mcp.Core`, lands here on the next bump

- [ ] **S1** Passing `fileName` crashes any tool — **High**. *Proof:*
      `get_document_info {"file":{"fileName":"03_pages_text.pdf"}}` → opaque error; unhandled
      `ArgumentException` at `FileResolver.ResolveAsync` → `GetDocumentInfoTool.cs:30`.
- [ ] **S2** Missing files return an opaque error — **High**. Every tool description promises text
      starting `Document-info lookup failed for …`; the client gets the raw invoke error instead.
      **This server has some of the best stderr diagnostics in the family and the client sees none
      of it.** Listing also capped at 20 entries.
- [ ] **S3** `isError` is set on crashes but not on real failures — **Med**.

Nothing to do in this repo for S1–S3 beyond re-testing after the Core bump.

### MCP wrapper — this repo

- [ ] **M1** Success message names a different file than the one written — **Low**. When the
      default output name already exists, the response says
      `Merged … into '01_pages_metadata_merged.pdf'` while the next line says
      `Saved to: /data/output/01_pages_metadata_merged (2).pdf`. An agent parsing the first line
      points at an **older file with different content**.
      *Fix:* build the message after dedup resolves the final name. **P1** — one-line ordering fix,
      removes a real agent trap.
- [ ] **M2** `merge` accepts at most 4 files — **Low**. Fixed `file1`…`file4` slots, no array;
      merging 5+ documents needs several round-trips with intermediate files.
      *Fix:* accept an array, keeping the numbered slots as aliases for compatibility. **P2**
- [ ] Document that mixed-format merges work — **Info**. The description says all inputs *"should
      be the same format family"*, but PDF + DOCX silently succeeds and produces a correct 18-page
      PDF. The behaviour is good; the docs just don't mention that mixed formats get converted to
      the first file's format. **P2**

### Product library — upstream

None found.

---

## Known issues & limitations

- Output collisions dedup to `' (N)'` rather than overwriting — deliberate, and the family-wide
  convention (shared with Watermark, Signature and Total). Redaction and Markdown currently
  overwrite instead; the family should converge on this one.
- Output names containing spaces and parentheses resolve fine as input via `output/…`, so
  round-trips work.

---

## Tools & functionality

- [ ] **M1** message/filename ordering fix. **P1**
- [ ] **M2** array input for `merge`. **P2**
- [ ] `split` — support non-PDF formats, or state the limitation in the description. **P2**
- [ ] `merge` — expose an output `fileName` parameter. **P2**

## Testing & CI

- [ ] Add the two mandatory probes: the **`fileName`-only form**, and a **missing file** asserting
      the promised `Available files:` text. Today's oracle passes on the exact defect. **P1**
- [ ] Add a `channel: [dnx, docker]` axis — the current matrix is dnx-only. **P1**
- [ ] Per-tool Linux smoke test in image CI. **P1**
- [ ] Regression test for M1: merge twice to the same default name, assert the reported name and
      the written name are identical. **P1**
- [ ] Not covered today: 5+ file merges, base64 input, password-protected documents, non-PDF
      split. **P2**
- [ ] macOS integration leg hangs (family-wide) — `timeout-minutes: 20` is committed locally but
      unpushed here. Push it, and stream the `dnx` child's stderr to an uploaded file. **P1**

## Documentation & discoverability

- [ ] Correct the format-family sentence in the `merge` description (see above). **P2**
- [ ] Document the `' (N)'` dedup convention in every write tool's description. **P2**
- [ ] Licensing section covering the metered option once it ships. **P1**
- [ ] Refresh the MCP Registry description when the tool set changes.

## Platform & infra (longer-term)

- [ ] Metered licensing (`GROUPDOCS_METERED_PUBLIC_KEY` / `_PRIVATE_KEY`) via
      `GroupDocs.Mcp.Core`, plus the `get_license_status` tool. **P1**
- [ ] HTTP/SSE transport for shared/team deploys (stdio stays default). **P2**
- [ ] Remote storage (URL / S3) via `GroupDocs.Mcp.Core`. **P2**

---

*Evidence: `TEMP_ThirdPartyAnalysis/merger.md` (per-product findings),
`ALL-PRODUCTS-REPORT.md` (10-product sweep), `VALIDATION-REPORT.md` (why the green suites miss
these). Conventions: any behaviour change ships with a `changelog/NNN-*.md` entry and a CalVer
bump. Integration tests target the published NuGet via `dnx`, so new-tool tests only pass once the
matching version is live.*
