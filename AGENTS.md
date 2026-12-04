> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

Este é o site de documentação da **API v2 da Pixzy** (cobranças Pix e webhooks). A fonte da verdade é o código da v2 (`/v1`): confira validações e formatos lá antes de documentar.

## Terminology

- Idioma: **português (PT-BR)**, com acentuação correta.
- Use "cobrança" (`charge`) para o recurso da API. "Transação" era o nome da v1 e só aparece no guia de migração.
- A API v2 não tem endpoints de saque nem de conta: não documente esses recursos.
- Valores monetários são sempre em **centavos** (R$ 10,00 = `1000`).
- Base URL da API: `https://api.pixzypay.com/v1`.
- Datas em ISO 8601 (UTC). Erros sempre em `{"error": {"code", "message"}}`.
- A especificação fica em `openapi.json` (OpenAPI 3.1); mantenha as páginas e o arquivo em sincronia.

## Style preferences

- Escreva em português, voz ativa e segunda pessoa ("você").
- Frases concisas — uma ideia por frase.
- Títulos em caixa de sentença (sentence case).
- Negrito para elementos de UI: Clique em **Configurações**.
- Formatação de código para nomes de arquivo, comandos, caminhos e campos da API.
- Cor primária da marca: `#0C56E9` (azul Pixzy).

## Content boundaries

{/* Define what should and shouldn't be documented */}
{/* Example: Don't document internal admin features */}
