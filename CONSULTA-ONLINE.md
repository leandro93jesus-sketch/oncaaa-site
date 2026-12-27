# Consulta online de preços

## Estado

Página adicionada em `consulta/index.html`, disponível como `/consulta/` quando publicada pelo GitHub Pages. Ela lê a coleção Firestore `produtos` com a mesma configuração Firebase já utilizada no `index.html` do site. O cliente não faz gravações.

## Campos lidos

- Busca: `nome`, `codigo`, `codigoBarras`, `sku`, `codigoInterno` e `barcode`.
- Preço: `preco`; promoção visível quando `precoAntigo > preco`.
- Disponibilidade: usa `estoque` só para apresentar “disponível” ou “indisponível”; não exibe a quantidade. Quando ausente, orienta a consultar a loja.
- Imagem: `imagem`, `foto`, `fotoUrl` ou primeiro item de `fotos`.
- Produto ativo: documentos com `ativo === false` são omitidos.

## Atualização e câmera

`onSnapshot` mantém o resultado e o documento `catalog_sync_metadata/status` atualizados em tempo real. O horário vem de `lastConfirmedAt`, gravado pelo Firestore como server timestamp na mesma transação que confirma o produto e a chave idempotente. Se o documento de metadados não existir, a página informa que o catálogo não forneceu o horário; ela não usa o relógio local do navegador como prova de sincronização.

Em `localhost`/`127.0.0.1`, a página conecta somente ao Firestore Emulator `127.0.0.1:8080` com o projeto sintético `demo-onca-sync`. Essa substituição não está ativa em outros domínios. O teste local usou dados sintéticos e não consultou o Firestore de produção.

A câmera usa `BarcodeDetector` e `getUserMedia` do navegador, exige HTTPS e permissão do visitante. Navegadores sem `BarcodeDetector` continuam permitindo busca digitada ou uso de leitor USB como teclado.

## Segurança e publicação

A página só lê dados. As regras Firestore atualmente encontradas permitem leitura pública e escrita a usuários autenticados. Não foram alteradas. O painel de administração existente deve continuar sendo a única via de edição até a política de autorização ser revisada.

O teste visual local passou em 1365 px e 390 px, incluindo busca por código de barras e cartão de promoção. Não houve câmera real, teste em dispositivo físico, leitura de dados de produção nem publicação. A regra atual também permite escrita a qualquer usuário autenticado; isso é um risco preexistente e não foi alterado. O serviço Admin do PDV ignora regras Firestore, então sua proteção depende de IAM e autenticação do serviço.

Ocultar quantidades no cartão é apenas uma decisão visual, não uma barreira de segurança: a regra atual permite ler documentos completos da coleção `produtos`, então o campo numérico `estoque` continua observável no tráfego Firestore. Para não expor quantidades, a homologação precisa aprovar uma projeção pública sem esse campo ou uma API intermediária que filtre os dados. Regras Firestore não filtram campos.

## Pendente para sincronização do PDV

O serviço intermediário e a fila persistente do app Windows estão implementados e foram testados localmente contra o Firestore Emulator. A integração com Firebase remoto ainda depende de um projeto de homologação, service account/identidade de workload com IAM mínimo, token do endpoint e host HTTPS. Não reutilizar credenciais do painel web nem gravar segredo no JavaScript público.

