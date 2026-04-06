# Integração Notion + Claude Code via MCP

Guia para conectar o Notion ao Claude Code usando o protocolo MCP (Model Context Protocol), permitindo que o Claude leia e escreva páginas do Notion diretamente na conversa.

---

## Pré-requisitos

- [Claude Code](https://claude.ai/code) instalado (extensão VS Code ou CLI)
- [Node.js](https://nodejs.org) instalado (versão LTS recomendada)
- Conta no [Notion](https://notion.so)

Verifique se o Node.js está instalado:

```bash
npx --version
which npx  # anote o caminho completo, ex: /usr/local/bin/npx
```

---

## Passo 1 — Criar uma integração no Notion

1. Acesse [notion.so/my-integrations](https://www.notion.so/my-integrations)
2. Clique em **New integration**
3. Dê um nome (ex: `Claude MCP`)
4. Escolha o workspace
5. Clique em **Save**
6. Na aba **Secrets**, clique em **Show** e copie o token (começa com `ntn_`)

---

## Passo 2 — Conectar páginas à integração

Para cada página do Notion que o Claude deve acessar:

1. Abra a página no Notion
2. Clique nos `...` (três pontos) no canto superior direito
3. Vá em **Connections**
4. Selecione a integração que você criou

> Sem esse passo, o Claude não verá nenhuma página mesmo com o token correto.

---

## Passo 3 — Configurar o Claude Code

Edite o arquivo `~/.claude/settings.json` e adicione a seção `mcpServers`:

```json
{
  "mcpServers": {
    "notion": {
      "command": "/usr/local/bin/npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "NOTION_TOKEN": "SEU_TOKEN_AQUI"
      }
    }
  }
}
```

> **Atenção:** use `NOTION_TOKEN` — **não** `NOTION_API_KEY`. O servidor MCP do Notion só reconhece `NOTION_TOKEN`.

> **Atenção:** use o caminho completo do `npx` (resultado do `which npx`). O VS Code não herda o PATH completo do shell.

Se o arquivo já tiver outras configurações (como `hooks`), apenas adicione a chave `mcpServers` dentro do JSON existente, sem sobrescrever o resto.

---

## Passo 4 — Testar

1. **Feche completamente** o VS Code (Command+Q no Mac) e reabra
2. Abra uma nova conversa com o Claude
3. Digite: `Liste as páginas do meu Notion`

O Claude deve listar as páginas conectadas à integração.

---

## Solução de problemas

### Erro 401 — "API token is invalid"

- Verifique se a variável é `NOTION_TOKEN` (não `NOTION_API_KEY`)
- Confirme que o token está correto em [notion.so/my-integrations](https://www.notion.so/my-integrations)
- Teste o token diretamente:
  ```bash
  curl -s https://api.notion.com/v1/users/me \
    -H "Authorization: Bearer SEU_TOKEN_AQUI" \
    -H "Notion-Version: 2022-06-28"
  ```
  Se retornar seus dados, o token é válido.

### `npx` não encontrado

- Instale o Node.js em [nodejs.org](https://nodejs.org)
- Use o caminho completo no config: `which npx`

### As ferramentas do Notion não aparecem no Claude

- Confirme que editou `~/.claude/settings.json` (não `settings.local.json`)
- Reinicie o VS Code completamente após salvar o arquivo

### O Claude não vê nenhuma página

- Certifique-se de ter conectado as páginas à integração (Passo 2)

---

## Referências

- [Notion MCP Server (npm)](https://www.npmjs.com/package/@notionhq/notion-mcp-server)
- [Claude Code MCP documentation](https://docs.anthropic.com/en/docs/claude-code/mcp)
- [Notion API](https://developers.notion.com)
