# FetchSERP MCP Server for ChatGPT

A minimal MCP server that connects ChatGPT to the [FetchSERP](https://www.fetchserp.com) API. It speaks MCP over HTTP with JSON-RPC 2.0 and exposes the two tools ChatGPT connectors expect: `search` and `fetch`.

## Tools

| Tool | What it does | FetchSERP endpoint |
| --- | --- | --- |
| `search` | Returns keyword search volume | `GET /api/v1/keywords_search_volume` |
| `fetch` | Scrapes a URL | `GET /api/v1/scrape` |

## Endpoints

- `POST /mcp`: the JSON-RPC endpoint. Handles `initialize`, `tools/list` and `tools/call`.
- `GET /`: app name, version and the MCP endpoints

The server negotiates the protocol version and sets the `MCP-Protocol-Version` header on every response.

## Configuration

| Variable | Required | Notes |
| --- | --- | --- |
| `FETCHSERP_API_TOKEN` | Yes | Your FetchSERP API token |
| `FETCHSERP_BASE_URL` | No | Defaults to `https://www.fetchserp.com` |
| `PORT` | No | Defaults to `8000` |

Copy `.env.example` to see the expected values.

## Run it

```bash
pip install -r requirements.txt
export FETCHSERP_API_TOKEN="your-token"
python server.py
```

A `Procfile` and `runtime.txt` are included for hosts that use them.

## Connect it to ChatGPT

Deploy the server to a public HTTPS host, then add `https://your-host/mcp` as a custom MCP connector in ChatGPT.

## License

MIT. See [LICENSE](LICENSE).
