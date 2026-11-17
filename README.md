# gemini-cli-pdfluent

A [Gemini CLI](https://github.com/google-gemini/gemini-cli) extension that adds the [pdfluent-mcp](https://github.com/pdfluent/pdfluent-mcp) server. It reads, searches and fills PDFs from your current workspace folder. The server runs on your machine over stdio; your documents are not uploaded.

## Install

Needs Python 3.10 or later and [uv](https://docs.astral.sh/uv/).

```bash
gemini extensions install https://github.com/pdfluent/gemini-cli-pdfluent
```

Restart Gemini CLI, then ask it about a PDF in the folder you started it in. The server can only read and write inside that folder.

## Tools

`extract_markdown`, `extract_text`, `extract_tables`, `extract_blocks`, `get_metadata`, `search`, `list_form_fields`, `fill_form`, `vision_advice`.

## Licence

This extension is MIT. The `pdfluent-mcp` server it starts is AGPL-3.0-only or under a commercial licence; see https://github.com/pdfluent/pdfluent-mcp.
