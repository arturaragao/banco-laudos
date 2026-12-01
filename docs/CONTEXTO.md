# Continuar em outro PC, o que é e decisões — banco-laudos (literal do PROMPT.md/CLAUDE.md, 01/12/2026)

## 0. Para continuar em outro computador
1. Pedir ao Claude Code: "leia o PROMPT.md do repositório arturaragao/banco-laudos e o extensao-laudos-vue/PROMPT.md do
   arturaragao/Artur- e vamos continuar". Precisa de Git + `gh` logado (`gh auth login`) e Node.js.
2. Clonar: `gh repo clone arturaragao/banco-laudos` (público) e `gh repo clone arturaragao/Artur-` (privado; branch padrão
   `main`). No banco-laudos: `npm i` e `npm test` (21 testes) · `npm run dev` = http://localhost:8765
   (a extensão também conversa com essa origem).
3. Publicar = `git push` na `main` do banco-laudos (GitHub Pages atualiza em ~1 min; o service worker busca a versão nova —
   subir `CACHE` no `sw.js` a cada publicação). Extensão = PR + merge automático na branch padrão do Artur- e subir `version`.
4. Usar o app (qualquer aparelho): https://arturaragao.github.io/banco-laudos/ › ☁ Conectar (conta Google do Drive dele).
   Num PC novo com a extensão: instalar a extensão como diz o PROMPT.md dela, abrir o app e ⇅ (traz os laudos da extensão).

## 1. O que é
App web (PWA) do Artur (radiologista) com o **banco de laudos** da extensão **Copiar Laudos Vue** (repo privado
`arturaragao/Artur-`, pasta `extensao-laudos-vue/`, ver o `PROMPT.md` de lá) fora do Chrome do PC: abre no **celular Android**
e em qualquer PC, com os dados no **Google Drive** do Artur. Mesma busca/filtros/edição da página Banco da extensão.
**Não gasta tokens** (tudo roda no navegador). Publicado em **https://arturaragao.github.io/banco-laudos/**
(repo **público** `arturaragao/banco-laudos` — só código, nenhum laudo; os dados ficam só no Drive, privados — LGPD).

## 2. Decisões do Artur (16/10/2026)
- Opção escolhida: **PWA + Google Drive** (outras avaliadas: extensão no celular/Kiwi, GitHub como banco, Supabase,
  Obsidian, Remote Desktop, só Notion). Se o Drive ficar pesado, **migrar para o Supabase**: só trocar o adaptador
  (`lib/drive.js`) por outro com as mesmas funções (ver `lib/nuvem.js`) + um script de cópia única.
- Volume: ~600 laudos (crescendo muito), ~4 imagens por laudo em média.
- **Extensão continua como está** (Banco + Notion). Só foram **acrescentadas** a ponte com o app e a opção de desligar a
  sincronização com o Notion. Notion fica por enquanto, desligável.
- **Tirados os filtros de idade e sexo** (o cartão ainda mostra idade/sexo).
- Mesmas preferências de trabalho da extensão: poucos tokens, testar a lógica em node, o Artur faz os testes de uso.

@PROMPT.md

Testes: `npm i && npm test` (rodam sozinhos a cada push). Ao mexer em `lib/`, acrescente um caso em `ferramentas/testes.mjs`.
