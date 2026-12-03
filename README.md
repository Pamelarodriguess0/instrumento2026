# Instrumento 2026

## Sobre o projeto

O Instrumento 2026 é um sistema de gerenciamento de uma loja de instrumentos musicais, desenvolvido durante a disciplina de Java Web.

O projeto tem como objetivo gerenciar instrumentos, categorias, fornecedores, estoque, clientes, colaboradores e vendas, contando também com recursos de autenticação, autorização e segurança.

## Tecnologias utilizadas

- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- PostgreSQL
- Liquibase
- Maven
- JWT
- OpenAPI / Swagger
- JUnit
- JaCoCo
- Postman e Newman
- Git e GitHub

## Funcionalidades

### Gerenciamento comercial

- Cadastro e gerenciamento de categorias.
- Cadastro e gerenciamento de instrumentos musicais.
- Cadastro de fornecedores.
- Controle de entradas e saídas de estoque.
- Consulta de instrumentos abaixo do estoque mínimo.
- Cadastro de pessoas, clientes e colaboradores.
- Gerenciamento de vendas e seus respectivos itens.
- Validação de dados e tratamento de exceções.
- Filtros e paginação de resultados.

### Autenticação e segurança

- Criação segura da conta administrativa inicial.
- Armazenamento protegido de senhas.
- Autenticação utilizando JWT e Bearer Token.
- Controle de acesso por perfis ADMINISTRADOR e OPERADOR.
- Gerenciamento de contas de acesso.
- Renovação de tokens utilizando Refresh Token.
- Rotação de Refresh Token.
- Gerenciamento de sessões.
- Logout individual e global.
- Bloqueio temporário após cinco falhas de autenticação dentro de 15 minutos.
- Registro e consulta de eventos de segurança.

## Identificação do projeto

| Informação | Descrição |
|---|---|
| Nome | instrumento2026 |
| Tema | Controle de instrumentos musicais de uma loja |
| Entidade principal | Instrumento |
| Entidade de classificação | CategoriaInstrumento |
| Banco de dados | PostgreSQL |
| Instituição | Centro Universitário de Fernandópolis – UNIFEF |

## Entidades principais

### CategoriaInstrumento

Responsável pela classificação dos instrumentos musicais.

Exemplos: Cordas, Metais e Madeiras.

### Instrumento

Responsável pelo armazenamento das informações dos instrumentos comercializados pela loja.

- Código único.
- Nome do instrumento.
- Quantidade em estoque.
- Estoque mínimo.
- Preço unitário.
- Data de cadastro.
- Status ativo ou inativo.
- Categoria.
- Fornecedor.

Uma categoria pode possuir vários instrumentos, enquanto cada instrumento pertence a uma categoria.

## Exemplos de registros

| Código | Instrumento | Categoria | Estoque | Preço unitário |
|---|---|---|---:|---:|
| INT001 | Violoncelo Eagle | Cordas | 5 | R$ 5.000,00 |
| INT002 | Sax Soprano Yamaha | Metais | 8 | R$ 1.500,00 |
| INT003 | Clarinete Michael | Madeiras | 3 | R$ 2.500,00 |

## Documentação das aulas

- [Aula 11 — Concorrência](docs/aula11/README.md)
- [Aula 12 — Autenticação e proteção de senhas](docs/aula12/README.md)
- [Aula 13 — JWT e Bearer Token](docs/aula13/README.md)
- [Aula 14 — Autorização por perfis](docs/aula14/README.md)
- [Aula 15 — Testes, cobertura e TDD](docs/aula15/README.md)
- [Aula 16 — Refresh Token e gerenciamento de sessões](docs/aula16/README.md)
- [Aula 17 — Proteção e auditoria da autenticação](docs/aula17/README.md)

## Testes e qualidade de código

O projeto possui testes automatizados para validação das regras de negócio, persistência, autenticação, autorização e segurança.

Resultados registrados no fechamento da Aula 15, em 16/11/2026:

| Indicador | Resultado |
|---|---:|
| Testes aprovados | 679 |
| Cobertura de linhas | 96,79% |
| Cobertura de branches | 90,05% |
| Portão de qualidade JaCoCo | Aprovado |

Os resultados e as etapas de desenvolvimento estão disponíveis na documentação das respectivas aulas.

## Postman

A coleção unificada do Postman está disponível na pasta [postman](postman).

A coleção reúne 17 pastas organizadas por funcionalidade, facilitando a execução dos testes e a demonstração dos endpoints da API.

Também são contemplados cenários de sucesso, validação de dados, autenticação, autorização e auditoria de segurança.

## Segurança das configurações

As configurações sensíveis devem ser definidas localmente por meio de variáveis de ambiente. Senhas, chaves JWT e tokens de autenticação não devem ser publicados no repositório.

## Finalidade acadêmica

Projeto desenvolvido durante a graduação, com aplicação prática dos conceitos de desenvolvimento de APIs REST, banco de dados, arquitetura em camadas, testes automatizados e segurança de aplicações.