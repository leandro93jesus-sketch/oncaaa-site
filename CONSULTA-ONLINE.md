# Consulta pública de produtos e preços

## Contrato de dados

A página `consulta/index.html` escuta exclusivamente `catalogo_publico` e `catalogo_publico_metadata/status`. Não lê `produtos` e não existe caminho alternativo para a coleção interna.

Os únicos campos públicos de produto são `nome`, `categoria`, `preco`, `precoAntigo`, `precoPromocional`, URL `imagem` HTTPS e `atualizadoEm`. O documento tem identificador no caminho, sem expor outros campos internos. A página não recebe código, barcode, estoque, custo, margem, fornecedor, marca nem estado administrativo. Produtos desativados deixam de existir na projeção pública; continuam registrados na origem/histórico.

Sem política comercial aprovada, a disponibilidade é exibida como “Consulte a loja”. A pesquisa cobre nome e categoria. Pesquisa por código/barcode e leitura pela câmera estão desativadas até autorização para publicar um campo de código.

## Horário

A página usa `catalogo_publico_metadata/status.lastConfirmedAt`, server timestamp escrito na mesma transação que confirma a atualização no Firestore. Se o documento ainda não existe, a interface informa que o catálogo não forneceu o horário; não substitui por hora do navegador.

## Ambiente e regras

Localhost usa o projeto sintético `demo-onca-sync` no Firestore Emulator `127.0.0.1:8080`. O restante do site continua com sua configuração Firebase pública existente. O Emulator não conecta à produção.

As regras de Emulator permitem leitura pública somente da projeção e do único metadata público, negam escrita pública e bloqueiam a leitura de `produtos`, ledger e metadata privado. Regras Firestore não protegem chamadas do Admin SDK, que dependem de IAM e credencial de servidor. As regras de produção não foram lidas nem alteradas nesta fase.

Migrar os consumidores atuais que ainda leem `produtos` antes de uma mudança de regra remota; caso contrário, o catálogo existente pode parar de funcionar. Validar o painel atual com a claim administrativa em ambiente de teste.

## Validação

O teste de Emulator verificou leitura da allowlist, ausência de campos proibidos, `403` para leitura de origem/escrita de projeção anônimas, idempotência, concorrência, atualização de preço/promo/categoria e remoção da projeção por desativação. A interface foi conferida em desktop e 390 px com dados sintéticos. Não houve teste remoto, câmera real, dispositivo físico ou publicação.

O Firebase web API key configurado na página é parte da configuração pública já usada pelo site; não é service account. Nenhum token de sincronização, credencial administrativa ou dado real foi incluído.

