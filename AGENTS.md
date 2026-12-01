# AGENTS.md

Clone do tabnews.com.br feito para estudo (curso.dev). Versões e comandos estão no `package.json`: leia antes de agir, não confie na memória.

## Princípios

- Faça o mínimo de código que resolve o problema por completo. Nada "para o futuro": sem abstrações, opções ou camadas que ninguém pediu.
- Só adicione uma dependência se a plataforma (Node, Web APIs, Next.js, React) não resolver. Justifique na descrição da mudança.
- Siga o estilo e a estrutura do código existente. Se um padrão precisa mudar, mude em todo lugar de uma vez.
- Cada mudança faz uma coisa só e deixa o projeto funcionando.

## Stack

- O projeto usa JavaScript (`.js`), não TypeScript.
- Next.js com App Router: rotas, layouts e páginas ficam em `app/`.
- Na dúvida sobre Next.js, consulte `node_modules/next/dist/docs/` (docs da versão instalada), não a sua memória.
- Prefira Server Components. Use `"use client"` só onde houver interatividade, o mais fundo possível na árvore.
- Regras de negócio ficam fora dos componentes de UI, em módulos que dá para testar sem renderizar nada.

## Qualidade

- Comportamento novo e não trivial vem com teste. Bug corrigido vem com um teste que o reproduz.
- Valide toda entrada que vem de fora (usuário, rede, banco) na fronteira do sistema.
- Segredos e acesso a dados ficam apenas no servidor.
- Use HTML semântico e garanta navegação por teclado.
- Antes de dizer que terminou, rode os testes (quando existirem) e `npm run build`. Tudo deve passar.

## Git

- Commits em Conventional Commits, uma linha: `tipo(escopo): descrição`.
- Nunca commite segredos (`.env*`, credenciais).

## Este arquivo

Atualize quando uma decisão de longo prazo for tomada (banco de dados, estratégia de testes, autenticação). Não repita aqui o que já está no código ou no histórico do git.
