---
name: cafir_imoveis_rurais-mcp
description: Skill da REST API do CAFIR (Imóveis Rurais) na MCP.AI: 1 endpoint em /api/cafir_imoveis_rurais. Consulta o Cadastro de Imóveis Rurais (CAFIR) a partir do CIB do imóvel. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# CAFIR (Imóveis Rurais) — REST API skill

Você tem acesso à **CAFIR (Imóveis Rurais)** REST API na MCP.AI.

> Consulta o Cadastro de Imóveis Rurais (CAFIR) a partir do CIB do imóvel. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/cafir_imoveis_rurais
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/cafir_imoveis_rurais/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"CIB":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/cafir_imoveis_rurais/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `cafir_imoveis_rurais_consultar`

Consulta o Cadastro de Imóveis Rurais (CAFIR) a partir do CIB do imóvel. _(POST /api/cafir_imoveis_rurais/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `CIB` | string | Sim | Parâmetro de consulta "CIB". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_cafir_imoveis_rurais` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
