# CAFIR (Imóveis Rurais)

### CAFIR (Imóveis Rurais) for Claude, ChatGPT and AI agents

Looks up the Rural Property Registry (CAFIR) from the property's CIB. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `CAFIR (Imóveis Rurais)`, URL `https://api.mcp.ai/p_cafir_imoveis_rurais`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=cafir_imoveis_rurais&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jYWZpcl9pbW92ZWlzX3J1cmFpcyJ9)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=cafir_imoveis_rurais&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_cafir_imoveis_rurais%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_cafir_imoveis_rurais
```

---

## 1 tool

| Tool | Description |
|---|---|
| `cafir_imoveis_rurais_consultar` | Consulta o Cadastro de Imóveis Rurais (CAFIR) a partir do CIB do imóvel. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_cafir_imoveis_rurais` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
