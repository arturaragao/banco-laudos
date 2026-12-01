# Banco de laudos (v2.2, 16/10/2026)

App web PWA do Artur (radiologista) com o banco de laudos da extensão "Copiar Laudos Vue" (repo privado `arturaragao/Artur-`, pasta `extensao-laudos-vue/`, ver o PROMPT.md de lá): abre no celular Android e em qualquer PC, dados no Google Drive dele. Não gasta tokens (tudo no navegador). Publicado em https://arturaragao.github.io/banco-laudos/ (GitHub Pages). Repo PÚBLICO: só código, nenhum laudo/dado de paciente (LGPD); dados só no Drive privado. Extensão na v1.12.2.
Pendência: Artur conferir a v2.2 na tela (filtros na barra verde, destaque aprendido) e testar PC+celular; depois decidir se a página Banco da extensão passa a abrir o app e se o Notion é desligado.

## Estrutura
- `index.html`, `app.js` (página) · `lib/` (filtros, secoes, laudo2notion = cópias EXATAS da extensão; regras, db, nuvem, drive, ponte, indice, classificacoes, aproximada, prefs, destaque, aprendizado, nomes) · `ui/visor.js` · `config.js` (clienteId OAuth) · `sw.js`, `manifest.webmanifest`, `icons/` · `ferramentas/` (testes.mjs, servidor.mjs, gerar_icones.mjs) · `privacidade.html`.

## Comandos
- `npm i && npm test` (24 testes; rodam a cada push) · `npm run dev` = http://localhost:8765 (a extensão também conversa com essa origem).
- Ao mexer em `lib/`, acrescente um caso em `ferramentas/testes.mjs`.
- Publicar = `git push` na `main` (Pages atualiza em ~1 min); subir `CACHE` no `sw.js` a cada publicação. Extensão = PR + merge no repo Artur- e subir `version`.
- Outro PC: `gh repo clone arturaragao/banco-laudos` e `Artur-` (privado), ler este arquivo + PROMPT da extensão; app em ☁ Conectar (Google do Drive); com a extensão, abrir o app e ⇅.

## Regras do Artur
- Opção escolhida: PWA + Google Drive (se pesar, migrar para Supabase trocando o adaptador `lib/drive.js`, mesmas funções de `lib/nuvem.js`). ~600 laudos (crescendo), ~4 imagens/laudo.
- Extensão continua como está (Banco + Notion desligável); app sem filtros de idade/sexo; poucos tokens, testar lógica em node, o Artur faz os testes de uso. Medidas tipo "nódulo > 8 mm" ele NÃO quis. "Achados" (etiquetas laranja) escondidos (voltam pondo "achado" em `GRUPOS` no app.js).
- Tema: claro verde (Clínico refinado) + escuro estilo Estação PACS (#0E1116, ciano #4FC3F7, âmbar).
- Nada repetido no Drive (imagem por hash SHA-256; laudo por acesso).

## Armadilhas ativas
- Regra de sync: vale o `mudadoEm` mais novo; apagar = lápide; ordem de envio = texto de todos os meses PRIMEIRO, depois imagens em paralelo (antes o Drive ficou só com imagens).
- Laudos copiados pela extensão só chegam ao Drive quando o app é aberto naquele PC (aba fixa). Token Google dura 1 h: botão vira "☁ Conectar e sincronizar".
- Cópias de `lib/filtros.js/secoes.js/laudo2notion.js`: ao mudar na extensão (ex. `RESUMO_VERSAO`), copiar para cá.
- Ao mexer nas regras de destaque (`lib/destaque.js`): olhar antes os laudos feitos à mão (gabarito, `lib/aprendizado.js`).
- Modalidade/TC-RM faltando na tela: pedir Ctrl+Shift+R e dizer o aparelho.

## Abrir sob demanda
- `docs/CONTEXTO.md` — passo a passo para outro PC, descrição completa e decisões de 16/10 · `docs/DADOS.md` — como os dados andam (Drive, ponte com a extensão, regra de merge, envio) · `docs/ARQUIVOS.md` — tabela de arquivos e campos locais × nuvem.
- `docs/FUNCOES-V2.md` — filtros, funções, destaque, títulos, relevância, v2/v2.1/v2.2 · `docs/OAUTH.md` — criar o ID OAuth no Google (refazer só se perder o projeto).
- `docs/HISTORICO.md` — cabeçalho de estado, testes de uso e pendências originais.
