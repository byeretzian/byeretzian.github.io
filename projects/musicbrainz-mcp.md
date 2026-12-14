---
layout: default
title: "MusicBrainz MCP server"
---

[← Back](/)

# An MCP server for MusicBrainz

[Code on GitHub](https://github.com/byeretzian/musicbrainz-mcp)

[MCP](https://modelcontextprotocol.io) (Model Context Protocol) is the standard way to give an AI assistant new tools. This server connects Claude, or any other MCP client, to [MusicBrainz](https://musicbrainz.org), the open music encyclopedia, so it can answer questions about artists, labels, discographies and tracklists from real data instead of memory. It's built on the official MCP Python SDK v2 and uses the free MusicBrainz API, with no key required.

## The tools

| Tool | What it's for |
|---|---|
| `search_artist` / `search_label` | Find an artist or label by name and get its ID |
| `get_artist_releases` / `get_label_releases` | List releases, filtered by type and status, with paging |
| `get_release` | Get one release's tracklist, durations, label and barcode |

MusicBrainz identifies everything by ID, so a typical request chains the tools: search, then list releases, then look up one release. Asked *"What were the first albums Warp Records put out, and what's on Artificial Intelligence?"*, Claude finds the label, lists its albums, and returns the first six CD albums by catalog number, with the full tracklist of the one asked about.

## Designing tools for a model, not a person

Most of the work was making the tools easy for a model to use correctly:

- **Tool descriptions are prompts.** Each one says when to use the tool and what to call next, and the server's instructions spell out the search, list, look-up order.
- **Error messages tell the model what to do next.** A 404 says the ID may be stale and to search again. Passing a name where an ID belongs is caught before any request is sent, with a pointer to the right search tool.
- **Structured, flattened output.** Pydantic models trim MusicBrainz's deeply nested JSON down to what a model needs, and publish an output schema.
- **Built for the API's limits.** MusicBrainz allows one request per second. A shared rate limiter queues parallel tool calls instead of getting them blocked, and busy-server errors are retried with backoff.
- **Honest paging.** MusicBrainz returns release lists in no particular order, so each page is sorted by date, and the results include `total` and `next_offset` so the model knows when there's more to fetch.

Every tool is marked read-only, so clients know calling it can't change anything.

## Testing

30 tests cover the HTTP client, the data models, and every tool end to end through an in-memory MCP client, with the API mocked. A separate opt-in test suite runs against the live API. CI runs lint and the mocked tests on every push.

Stack: Python, MCP Python SDK v2, httpx (async), Pydantic, pytest, respx, GitHub Actions.
