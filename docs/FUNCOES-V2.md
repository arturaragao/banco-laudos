# Funções e filtros escolhidos (v2, v2.1, v2.2) — banco-laudos (literal do PROMPT.md, 01/12/2026)

## 7. v2 (16/10/2026): layout, filtros e funções escolhidos pelo Artur
**Layout**: opção 1 (Clínico refinado, verde) + **tema escuro no estilo da opção 2** (Estação PACS: #0E1116, ciano #4FC3F7,
destaque âmbar). Botão ◐ alterna; Configurações › Tema: automático/claro/escuro. **Conclusão completa** em todo cartão.
No PC (≥ 1000 px) os filtros ficam numa barra lateral; no celular, no botão "Filtros".
As outras opções mostradas (não escolhidas): 3 Editorial, 4 Facetas (a ideia de facetas entrou mesmo assim), 5 Material.

**Filtros escolhidos** (sugestões 1, 2, 3, 5, 6, 7, 8 — a 4, medidas tipo "nódulo > 8 mm", ele NÃO quis):
- facetas com contagem: Modalidade, Exame, Médico, Classificações, Achados, Coleções (a contagem de cada grupo ignora o
  próprio grupo; 8 por grupo + "todos");
- classificações por regra (`lib/classificacoes.js`): BI-RADS, TI-RADS, LI-RADS, PI-RADS, Lung-RADS, O-RADS, Bosniak, Fleischner;
- buscar em Tudo / Conclusão / Achados / Indicação;
- busca aproximada (`lib/aproximada.js`): palavra que não existe em nenhum laudo vira a mais parecida e aparece
  "Busquei por …";
- etiquetas de achado / classificação / coleção clicáveis no cartão;
- períodos rápidos (7 d, 30 d, 12 m, datas) e ordem (recentes, antigos, relevância);
- buscas salvas + histórico (sincronizados). Número de acesso (5+ dígitos) na busca acha o laudo direto.

**Funções escolhidas** (todas as 10):
termos buscados destacados (`<mark>`) · favorito ★, coleções e nota pessoal (anotações `fav`, `colecoes`, `nota`,
`lixeiraEm` + `anotEm`; não vão para a extensão nem mexem no Notion) · visor de imagens em tela cheia (`ui/visor.js`:
deslizar, pinça, dois toques, roda do mouse, setas) · laudos parecidos (mesmas etiquetas/classificações, +exame igual) ·
estatísticas da busca (por mês, achados, classificações, exames, médicos; tocar filtra) · modo estudo (imagens primeiro,
conclusão escondida) · frases-modelo (＋ Frase no laudo aberto usa o trecho selecionado; ⋯ › Frases-modelo) · exportar
CSV (Excel, ";") e PDF (imprimir) · lixeira de 30 dias (depois vira lápide e as imagens saem do Drive) · atalhos
(`/` `j` `k` Enter `f` `e` `c` `t` Esc `?`).

**Sincronização v2**: junta por partes — conteúdo (`conteudoMudadoEm`) e anotações (`anotEm`) — então favorito no celular e
edição no PC no mesmo laudo ficam os dois. Preferências em `preferencias.json.gz` (`lib/prefs.js`, item a item: buscas,
histórico, frases, coleções). A ponte com a extensão compara só o conteúdo e preserva as anotações do app.
Arquivos novos: `lib/indice.js` (índice, facetas, ordem, destaque, parecidos, estatísticas), `lib/classificacoes.js`,
`lib/aproximada.js`, `lib/prefs.js`, `ui/visor.js`. Testes (na v2): 18 em `ferramentas/testes.mjs`.

## 8. v2.1 (16/10/2026): ajustes pedidos depois de ver a v2
- **"Achados" (etiquetas laranja) escondidos**: some do cartão, dos filtros e das estatísticas. Os dados continuam salvos
  (`etiquetas`, grupo `achado` no `lib/indice.js`); para voltar, pôr "achado" em `GRUPOS` no `app.js`.
- **Destaque novo da conclusão** (`lib/destaque.js`, só no app; o `destacarConclusao` da extensão continua igual lá):
  item normal/recomendação/comparação/irrelevante (pequeno derrame, alterações degenerativas, granulomas calcificados, cistos
  simples, "não se aplica"...) fica sem destaque; no item alterado destaca o ACHADO + adjetivos ("Nódulo pulmonar sólido"),
  o diagnóstico depois de "sugestivo de/compatível com" e as classificações; nunca medidas, lado, lugar, "leve/discreto" ou
  trecho negado. O negrito/sublinhado antigo da conclusão (vindo do Notion) é trocado por este, menos nos laudos com
  `destaqueManual` (formatados à mão). Para afinar: o Artur manda "como está / como quero" e se ajustam as listas
  `NADA`, `ACHADOS`, `PARA`, `ANTES` do `lib/destaque.js` (+ teste em `ferramentas/testes.mjs`).
- **Títulos agrupados** (`lib/nomes.js`, `tituloExame`): sem "DE/DA/DO/DOS/DAS", ABDÔMEN/ABDOMEN → ABDOME, TOMOGRAFIA → TC,
  RESSONÂNCIA → RM, ULTRASSONOGRAFIA → US; a grafia mais usada (com acento) vira a oficial. "TC DE TÓRAX" = "TC TÓRAX".
- **Médicos** (`nomeMedico`): sem "Dr./Dra.", só a primeira letra de cada nome maiúscula ("João da Silva").
- **Modalidade**: lê "ct", "CT\SR"... e, sem modalidade, o começo do título — não aparece mais um "TC" repetido.
- **Filtros em cima** da lista (não mais na lateral), abrem/fecham no botão "Filtros" (no PC começam abertos).
- **Períodos**: Tudo · Hoje · 3d · 7d · 30d · 3m · 12m (+ datas no painel). **Tirado o "Com imagem".** ★ = só favoritos.
- **Relevância** = laudos com alterações mais raras/interessantes/complexas primeiro: soma da raridade (idf) dos 3 achados e
  classificações mais raros do banco + gravidade (neoplasia, TEP, aneurisma, RADS alto...) + nº de itens alterados.
  Normais no fim. Testes: 21.

## 10. v2.2 (16/10/2026, noite): pedidos do Artur
- **Destaque aprendido** (`lib/aprendizado.js`): laudo com negrito feito à mão = `destaqueManual` OU editado (`conteudoEditadoEm`) com
  o negrito da conclusão diferente do automático da extensão (`destacarConclusao`). Esses ficam como ele deixou, e deles sai
  `sempre` (trechos que ele destacou e o app não) e `nunca` (palavras que ele tirou mais vezes do que destacou), aplicados
  a todos os outros (`definirAprendizado` em `lib/destaque.js`). ⚙ Configurações mostra o que foi aprendido. **Ao mexer nas
  regras do destaque: olhar antes os laudos feitos à mão (são o gabarito).**
  Causa achada: os 3 laudos que ele editou no Notion perdiam a marca — a extensão (1.12.2) agora marca `destaqueManual` em
  `edicoesDoNotion` quando o negrito difere do automático (`negritoAMao`).
- **Filtros na barra verde**: cada grupo (Modalidade, Exame, Médico, Classificações, Coleções, Laudos, Datas, Buscas salvas) é
  um botão que abre as opções por cima (`.dd/.pop`, com campo Procurar quando há mais de 10); "✕ Limpar (n)" quando há filtro.
  Igual no PC e no celular (linha quebra, nada escondido). Saíram o botão "Filtros" e a alça de altura.
- **Médicos**: sem "(DR)/(DRA)/(DR. )" e na ordem certa: "SANTOS LIMA, ANA" -> "Ana Santos Lima" (`nomeMedico`).
- **Modalidade**: título primeiro (TC/RM/ANGIOTOMOGRAFIA/RNM/URO-TC...), depois a do portal (TC/RM antes das outras), depois
  o texto do laudo. Com os 656 laudos reais deu TC 380 · RM 274 · Outros 2 ("OUTROS LAUDOS" = complementos). Se o Artur
  ainda vir TC/RM faltando, pedir para recarregar (Ctrl+Shift+R) e dizer em qual aparelho. Testes: 24.

