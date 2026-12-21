# LeanToken evaluation protocol (stage 1)

Candidate release: [v0.1.28](https://github.com/morluto/leantoken/releases/tag/v0.1.28), observed 2026-12-21. [Upstream measurement method](https://github.com/morluto/leantoken/blob/v0.1.28/docs/measurement.md). No third-party binary, hook, MCP server, or configuration has been installed or executed.

## Measured manual context baseline

Public synthetic corpus: [Source Lab at commit 3afc863](https://github.com/katiale902/source-lab/tree/3afc86334349e81c1970eafe215f8b06904975a9/labs/receipt-investigation).

Fixed task: explain how the analyzer orders interleaved request records, handles duplicate sequence numbers, distinguishes errors from explicit denials, and which tests establish those properties.

- Broad baseline: raw text of README.md, analyze.py, events.json and test_analyze.py in the receipt investigation directory, concatenated without added separators. **5,505 characters**.
- Manual targeted baseline: analyze.py lines 17–29 and test_analyze.py lines 7–24, each terminated by a newline. **1,610 characters**.
- Reduction in raw character count: **70.75%**. The selected excerpts show grouping, duplicate rejection, sequence ordering, separate first error and denial fields, and corresponding regression assertions. They do not show all input validation or the full fixture.
- Counts exclude tool wrappers, system prompts, filenames and model output. Characters are not tokens. This is a single manually curated example, not a benchmark of LeanToken or an estimate of account savings.

## Next experimental stage

On a disposable public checkout with no credentials:
1. Obtain separate approval for running the tool. Review the versioned source, dependency/license requirements and release checksums. Use the exact pinned version, no global install, no automatic MCP/agent settings changes, no `--yes`, and no private code.
2. Compare baseline and candidate on the same questions, pinned revision, model and context budget. Record actual reported input tokens including protocol overhead, short-answer accuracy against known evidence, time and failures. Compare at least five varied tasks; repeat independently.
3. Reject if correctness decreases, source is transmitted unexpectedly, setup modifies configuration without consent, or task scope expands. Keep regular GitHub connector and local tools as fallback. Report results and request adoption approval before configuring Claude or Codex.

Release digest observed in metadata for Linux x86_64 archive: `sha256:4cb2eb821407e5adb0eab67ba5b7450bb854e1df09e54cd105f53ad6bc8c3a55`. This digest has not been verified against downloaded bytes. Do not treat metadata as proof a binary is safe.

Current decision: manual scoped context retrieval is usable now; LeanToken live comparison remains pending because external tool execution and host configuration are unapproved.
