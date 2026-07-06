# WorksForms

Sistema desktop feito com Electron para cadastro de clientes, controle de vendedores, vendas, parcelas e ordens de servico de otica. A aplicacao usa telas HTML no frontend e um banco SQLite local para armazenar os dados.

## Visao geral

O sistema abre pela tela `frontend/index.html`, onde e possivel cadastrar ou editar fichas de clientes. A comunicacao entre as paginas HTML e o processo principal do Electron acontece por IPC, usando os canais definidos em `main.js`.

Os dados sao gravados em SQLite com `better-sqlite3`. Em desenvolvimento, o banco fica em `dev-data/TESTE.db`; em producao, fica na pasta de dados do usuario do Electron com o nome `ramos.db`.

## Principais tecnologias

- Electron
- Node.js
- better-sqlite3 e sqlite3
- PDFKit
- Bootstrap via CDN nas paginas HTML
- electron-builder para gerar instalador

## Telas do sistema

- `frontend/index.html`: cadastro e edicao de clientes.
- `frontend/lista.html`: listagem de fichas cadastradas, selecao de clientes, geracao de PDF e abertura de venda.
- `frontend/vendedor.html`: cadastro de vendedores.
- `frontend/listaVendedores.html`: listagem, ativacao/desativacao e acesso as vendas por vendedor.
- `frontend/vendasPorVendedor.html`: consulta de vendas por vendedor e periodo.
- `frontend/venda.html`: registro de venda para um cliente, com vendedor, produto, pagamento e parcelas.
- `frontend/listaVenda.html`: listagem de vendas, parcelas, comprovantes e acesso a ordem de servico.
- `frontend/oculosOS.html`: cadastro e edicao de ordem de servico de oculos.
- `frontend/listaOS.html`: listagem e atualizacao de status das ordens de servico.

## Principais funcoes

### Cadastro de clientes

- Salva fichas com dados pessoais, documentos, endereco, telefones e observacoes.
- Atualiza fichas existentes.
- Lista os cadastros em ordem decrescente de ID.
- Gera PDF individual ou multiplo com os dados das fichas.

### Vendedores

- Cadastra vendedores em letras maiusculas.
- Lista todos os vendedores.
- Lista apenas vendedores ativos para uso em vendas.
- Permite ativar ou desativar vendedor.
- Verifica se um vendedor possui vendas antes de consultar historico.

### Vendas e parcelas

- Registra venda vinculada a cliente e vendedor.
- Armazena produto, valor total, forma de pagamento, entrada e parcelas.
- Lista vendas com suas parcelas e ordem de servico vinculada.
- Permite marcar parcelas como pagas ou pendentes.
- Permite anexar e abrir comprovantes de parcelas.

### Vendas por vendedor

- Agrupa vendas por ano e mes.
- Busca vendas de um vendedor em periodo especifico.
- Quando solicitado, carrega o periodo mais proximo que possui vendas.

### Ordem de servico

- Cria ordem de servico vinculada a uma venda.
- Armazena dados de lente, armacao, medico/doutor, datas e medidas oftalmicas.
- Atualiza ordens existentes.
- Lista ordens de servico.
- Atualiza status da ordem, como producao ou entrega.

## Estrutura do banco

As tabelas principais sao criadas em `database/dbInit.js` e tambem existem garantias de criacao em `database/database.js`.

- `ficha_cadastro`: dados dos clientes.
- `vendedor`: cadastro e status dos vendedores.
- `venda`: vendas vinculadas a cliente e vendedor.
- `parcela`: parcelas das vendas e comprovantes.
- `ordem_servico`: dados tecnicos da ordem de servico de oculos.

O projeto possui migracoes simples para garantir colunas novas na tabela `venda`, como `entrada`, `vendedorId` e `nomeVendedor`.

## Como executar

Instale as dependencias:

```bash
npm install
```

Inicie a aplicacao:

```bash
npm start
```

Gere o instalador/build:

```bash
npm run dist
```

## Observacoes sobre Git

Este repositorio foi configurado para permitir versionar apenas paginas HTML. O arquivo `.gitignore` ignora todos os arquivos por padrao e libera somente diretorios e arquivos com extensao `.html`.

Com essa regra, ao executar `git add .`, apenas paginas HTML ficarao preparadas para commit.
