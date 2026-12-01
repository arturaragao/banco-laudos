# Arquivos do projeto — banco-laudos (literal do PROMPT.md, 01/12/2026)

## 4. Arquivos
| Arquivo | Papel |
|---|---|
| `index.html`, `app.js` | a página (porte do `banco.html/js` da extensão); ⚙ Configurações num `<dialog>` |
| `lib/filtros.js`, `lib/secoes.js`, `lib/laudo2notion.js` | **cópias exatas** das da extensão — ao mudar lá (ex.: `RESUMO_VERSAO`), copiar para cá |
| `lib/regras.js` | edição (`camposDaEdicao`) e resumo (`recalculo`) = `salvarEdicao`/`recalcularResumos` do background da extensão |
| `lib/db.js` | IndexedDB `bancoLaudosApp` (laudos, imagens em cache, meta) |
| `lib/nuvem.js` | sincronização com qualquer nuvem (adaptador) |
| `lib/drive.js` | adaptador Google Drive + login |
| `lib/ponte.js` | conversa com a extensão (`window.postMessage` ↔ `ponte.js` da extensão ↔ `ponte()` no background dela) |
| `config.js` | **`clienteId`** do OAuth (já preenchido) |
| `sw.js`, `manifest.webmanifest`, `icons/` | PWA (abre offline; instalar pelo Chrome › "Adicionar à tela inicial") |
| `ferramentas/testes.mjs` | 18 testes da sincronização (Drive e extensão falsos, PC + celular): `npm i && npm test` |
| `ferramentas/servidor.mjs` | servidor local `http://localhost:8765` (a extensão também conversa com essa origem) |
| `ferramentas/gerar_icones.mjs` | gera os ícones |
Campos só locais (não vão à nuvem): `nuvemEm`, `imgsLocais`. Na nuvem: `imgs` (ids das imagens no Drive), `mudadoEm`, `apagado`.
