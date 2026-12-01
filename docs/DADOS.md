# Dados, sincronização e Drive — banco-laudos (literal do PROMPT.md, 01/12/2026)

## 3. Como os dados andam
```
Portal Vue Motion → extensão (banco do Chrome do PC) ⇄ app aberto NESSE PC (ponte.js) ⇄ Google Drive ⇄ app no celular/outros PCs
                                         ↘ Notion (Notas Tomografia), se ligado nas Opções da extensão
```
- **Drive**: pasta "Banco de laudos" com um arquivo por mês do exame (`laudos-2026-10.json.gz`: texto de todos os laudos
  do mês, gzip) e a subpasta "imagens" (um arquivo por imagem chave). Escopo `drive.file` (o app só vê o que criou).
- **Regra**: vale o registro com o `mudadoEm` mais novo. Apagar = lápide `{acc, data, apagado: true, mudadoEm}`.
  Antes de gravar um mês, confere se outro aparelho mexeu nele (versão do arquivo) e junta.
- **Ponte com a extensão** (só no PC onde ela está): ao abrir o app, ele traz da extensão os laudos novos/editados (com as
  imagens) e leva para ela as edições/exclusões feitas no app. Compara o momento em que o **conteúdo** mudou
  (`max(salvoEm, conteudoEditadoEm, resumoManualEm)` na extensão), porque a sincronização com o Notion mexe no `editadoEm`
  sem mudar o texto. Edição levada à extensão → ela reescreve o toggle no Notion na próxima sincronização.
  **Limite**: laudos copiados pela extensão só chegam ao Drive quando o app é aberto naquele PC (deixar uma aba fixa).
- **Ordem do envio** (corrigida em 16/10 depois do 1º teste: o PC mandava as imagens primeiro, uma a uma, ~2 s cada; a aba
  parou no meio e o Drive ficou só com imagens, sem nenhum `laudos-*.json.gz`, e o celular não recebeu nada): agora vai
  **primeiro o texto de todos os meses**, depois as imagens **4 laudos em paralelo**, regravando os meses a cada 20 laudos;
  cada imagem enviada é anotada na hora (se parar, continua de onde parou). Durante a sincronização a tela não dorme
  (Wake Lock).
- **Nada repetido no Drive** (pedido do Artur): cada imagem leva o hash SHA-256 (`appProperties.hash`); antes de enviar, o app
  procura uma igual (mesmo hash, ou mesmo nome `acesso_i` das antigas) e reaproveita. As cópias repetidas da 1ª tentativa
  são apagadas uma vez (`limparRepetidas`, `meta.limpezaImagens`), só no PC que envia as imagens e depois de enviar tudo;
  nunca apaga uma imagem que algum laudo usa (`escolherRepetidas` em `lib/drive.js`). Laudo nunca repete (chave = acesso).
- **Celular**: o texto de todos os laudos fica no aparelho (busca offline); as imagens baixam do Drive ao abrir o laudo e
  ficam guardadas.
- **Login Google**: token de 1 h, sem servidor (Google Identity Services). Depois de 1 h, o botão vira
  "☁ Conectar e sincronizar" (um toque; a janelinha do Google abre e fecha sozinha).

