# efinix-docs-mcp (beta)

Efinix documentation search for coding agents and developer tools. It gives your agent grounded, cited excerpts from Efinix technical content: user guides, data sheets, pinouts, application notes, primitives, IP cores, code samples, the support FAQ and Efinix Support Forum threads.

- **Works offline.** The documentation index and the search models are local. Nothing is sent over the network, and there is no telemetry.
- **Retrieval only.** Your agent's own model writes the answer from the excerpts this returns.
- **Understands Efinix questions.** Device families, part numbers, packages, signal and pin names, registers and timing parameters are recognised, and the search is tuned for them.
- **Asks when the answer depends on the device.** If the answer differs between families or parts, the result tells your agent which choice to put to the user.
- **Cites its sources.** Every excerpt carries the document name, section, version and a link to the document (or to the forum thread).

## Install

```bash
pipx install efinix_docs_mcp-0.4.2-py3-none-any.whl     # or: uv tool install ... / pip install ... in a venv. Python 3.11 to 3.13 (3.14+ is not supported yet: onnxruntime has no wheels for it)
efx-docs-mcp install-data efx-docs-data-G22-forum.tar.gz.part01   # the data bundle came as efx-docs-data-G22-forum.tar.gz.part01, .part02, ...; give any one part, keep them in one folder
# (manual join, if you prefer: cat efx-docs-data-G22-forum.tar.gz.part* > efx-docs-data-G22-forum.tar.gz; on Windows: copy /b efx-docs-data-G22-forum.tar.gz.part01+...part05 efx-docs-data-G22-forum.tar.gz; the joined file's checksum is in efx-docs-data-G22-forum.tar.gz.sha256)
efx-docs-mcp doctor                                      # ends with "all checks passed"
efx-docs-mcp config --client claude-code                 # prints the configuration to add to your agent
```

`doctor` checks the Python version, the dependencies, every data file against the bundle's manifest, and runs a query. To confirm the bundle is the one that was released, compare the archives with the `SHA256SUMS` file that came with them. For a reproducible install use the tested dependency versions: `pip install efinix_docs_mcp-0.4.2-py3-none-any.whl -c constraints-tested.txt`.

## Updating the data

Between full bundles, Efinix may publish a small incremental update, `efx-docs-delta-<from>-to-<to>.zip`. It applies only to the data version named in its file name.

```bash
efx-docs-mcp update efx-docs-delta-G22-forum-to-G23-forum.zip --dry-run   # checks the update and shows what would change; changes nothing
efx-docs-mcp update efx-docs-delta-G22-forum-to-G23-forum.zip             # applies it, then runs doctor
efx-docs-mcp rollback                                         # goes back to the previous data (run it again to undo the rollback)
```

Restart your agent or MCP client afterwards so it loads the new data. The update is checked against its own checksums, built next to your installed data, verified, and only then swapped in; if anything fails, your installed data is left as it was. If `update` says the update is for a different data version or package release, install the full bundle with `install-data` instead. As with the bundle, compare the file with the `SHA256SUMS` that came with it. `update` needs a package release that includes it (`efx-docs-mcp --help` lists the commands).

## Use it

**MCP server (stdio)** for any MCP client. `efx-docs-mcp config --client claude-code|claude-desktop|cursor|generic` prints the exact configuration, with absolute paths so GUI clients work.

**Command line**, for scripts and agents that run shell commands. Each tool is one command that prints JSON:

```bash
efx-docs-mcp tools
efx-docs-mcp call search_docs '{"query": "What is the max voltage on VDD for Ti60?"}'
efx-docs-mcp call get_pinout '{"package": "T20F324", "pin": "A18"}'
```

**Python**, in-process:

```python
from efx_docs_mcp.cli import setup
setup()
from efx_docs_mcp import tools
r = tools.search_docs("What net is ball A18 assigned to on the T20F324 package?")
print(r["status"], [h["doc_name"] for h in r["hits"]])
```

## Tools

| tool | use it for |
|---|---|
| `search_docs(query, top_k=8, clarification=None)` | any question about Efinix devices, Efinity, IP cores, pinouts, registers or timing. Returns ranked excerpts with `doc_name`, `source_path`, `device_family`, `doc_version`, `text` and `url` |
| `get_topic(source_path, doc_name=None, offset=0)` | the full topic behind a hit (paged) |
| `get_table(table_id, source_path=None, offset=0)` | a whole register map, port list or pin table (paged) |
| `get_pinout(package, pin, device=None)` | exact ball or net lookup in the device pinout spreadsheets |
| `search_examples(query, top_k=3)` | verbatim code samples: Verilog templates, SDC, Tcl |
| `index_info()` | the documentation snapshot label and date, so your agent can say how current the answer is |

`search_docs` returns a `status`:

- `ok`: ranked excerpts to answer from.
- `ambiguous`: the answer depends on the device or family. Ask the user, then call again with the same query and `clarification=<the chosen candidate>`.
- `low_confidence`: the excerpts are weak matches; your agent can rephrase with specific device, feature or signal names.
- `no_results`: nothing matched.

See `INTEGRATION.md` for how to wire it into an agent: query phrasing, handling `ambiguous`, and safe use of retrieved text.

## Feedback

This is a beta. Please discuss problems, wrong results and questions in the Efinix forum topic for this package: https://forum.efinix.net/t/efinix-technical-content-mcp-package/4219

When you report a problem, include the question, the exact tool call and its JSON result, what you expected (with the documentation page), and the output of `efx-docs-mcp info`. That output carries the package version, snapshot label and dependency versions, and no document text.
