# Outro Lado — Painel de Exibição

Extensão para Owlbear Rodeo: o Mestre carrega, pré-visualiza, publica, oculta e remove documentos HTML interativos. Os jogadores veem apenas uma tela preta ou o documento publicado.

## Instalação

Manifesto: https://github.com/Onze1Onze/Visualizador-HTML/blob/main/manifest.json

1. Adicione o manifesto como extensão no Owlbear Rodeo.
2. Ative a extensão na sala.
3. O Mestre seleciona um arquivo `.html`, confere a prévia e publica.
4. Os jogadores recebem a versão publicada; ocultar ou remover retorna suas telas ao preto.

## Desenvolvimento

Requer Node.js 20 ou superior. Execute `npm test` e `npm run check`.

A sincronização usa metadados pequenos para o estado e `OBR.broadcast` em blocos de 10 KiB com confirmações e hash SHA-256. Os documentos são guardados no IndexedDB local do Mestre e transferidos para os jogadores. Sem um servidor externo, o Mestre precisa permanecer conectado à sala para que novos participantes recuperem o documento.
