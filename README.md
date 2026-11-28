# Sistema de Controle de Produtos e Estoque

Sistema web desenvolvido com **Python e Flask** para gerenciamento de produtos, controle de estoque e acompanhamento de movimentações.

O projeto foi construído com foco no aprendizado e na aplicação de conceitos de desenvolvimento backend, organização de código, arquitetura de aplicações web, banco de dados e regras de negócio.

Este repositório tem como objetivo apresentar visualmente a aplicação e suas funcionalidades por meio de capturas de tela.

## Demonstração do sistema

### Dashboard

Visão geral do sistema, com informações relevantes para o acompanhamento do estoque.

![Dashboard do sistema](screenshots/dashboard.jpeg)

### Gerenciamento de produtos

Listagem, consulta e gerenciamento dos produtos cadastrados.

![Listagem de produtos](screenshots/estoque.jpeg)

### Pesquisa e filtros

Interface de consulta dinâmica para facilitar a localização e filtragem dos produtos.
![Pesquisa Dinamica](https://github.com/jr-marins/projeto-produtos-portfolio/blob/main/screenshots/buscaFiltro.jpeg)

### Movimentações de estoque

Registro e acompanhamento das entradas e saídas de produtos, mantendo o histórico das operações.

![Movimentações de estoque](screenshots/historico.jpeg)

### Gerenciamento de fornecedores

Cadastro e consulta de fornecedores, com controle de situação cadastral.

![Cadastro de fornecedores](screenshots/Captura%20de%20tela%202026-10-28%20180535.png)

### Recebimento de mercadorias

Registro de recebimentos vinculados aos fornecedores, com possibilidade de incluir vários produtos em uma mesma operação e atualizar o estoque de forma integrada.
![Recebimento](https://github.com/jr-marins/projeto-produtos-portfolio/blob/main/screenshots/Captura%20de%20tela%202026-10-28%20180535.png)

<!-- Adicione aqui a captura de tela da funcionalidade de recebimentos -->

---

## Funcionalidades

- Cadastro, consulta, edição e exclusão de produtos.
- Pesquisa dinâmica e filtros de estoque.
- Dashboard com informações do estoque.
- Autenticação de usuários.
- Controle de acesso e proteção de rotas.
- Gerenciamento de usuários e permissões administrativas.
- Registro de entradas e saídas de estoque.
- Histórico de movimentações.
- Cadastro e gerenciamento de fornecedores.
- Registro de recebimentos de mercadorias.
- Associação de recebimentos a fornecedores e produtos.
- Controle transacional das operações de estoque.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem principal |
| Flask | Framework web |
| SQLAlchemy | ORM e persistência de dados |
| SQLite | Banco de dados |
| Flask-Migrate | Gerenciamento de migrações |
| JavaScript | Interatividade e consultas dinâmicas |
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização da interface |
| Jinja2 | Renderização de templates |
| Pytest | Testes automatizados |

## Organização e arquitetura

A aplicação utiliza o padrão Application Factory do Flask, com separação de responsabilidades entre diferentes componentes.

A estrutura contempla:

- **Models:** representação das entidades e relacionamentos do banco de dados.
- **Routes:** gerenciamento das rotas e requisições HTTP.
- **Services:** implementação das regras de negócio.
- **Templates:** estrutura das páginas utilizando Jinja2.
- **Authentication:** autenticação e controle de acesso.
- **Migrations:** controle de alterações na estrutura do banco de dados.

## Repositórios

**Código-fonte:**

[Projeto Produtos – Flask](https://github.com/jr-marins/projeto-produtos-flask)

**Portfólio visual:**

[Projeto Produtos – Portfolio](https://github.com/jr-marins/projeto-produtos-portfolio)

---

## Objetivo do projeto

Este projeto representa minha evolução prática no desenvolvimento de aplicações web com Python.

Durante seu desenvolvimento, foram trabalhados conceitos como arquitetura de aplicações, modelagem de dados, relacionamentos entre entidades, autenticação, regras de negócio, controle transacional e testes automatizados.

O desenvolvimento continua em evolução, com foco no aprimoramento da organização do código e na aplicação de boas práticas de desenvolvimento de software.
