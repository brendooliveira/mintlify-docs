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

Este é o site de documentação da **API do Pixzy** (pagamentos e saques via PIX).

## Terminology

- Idioma: **português (PT-BR)**, com acentuação correta.
- Use "transação" (não "cobrança") e "saque" (não "retirada").
- Valores monetários são sempre em **centavos** (R$ 10,00 = `1000`).
- Base URL da API: `https://app.pixzypay.com/api`.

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
