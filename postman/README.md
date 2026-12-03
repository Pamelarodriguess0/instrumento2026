# Instrumento 2026 no Postman

Importe a [coleção Instrumento 2026](Instrumento%202026.postman_collection.json).
Use a API iniciada com o profile `dev` apontando para um banco exclusivo de
demonstração. O [roteiro da Aula 17](../docs/aula17/persistencia.md#execução-local-para-a-apresentação)
explica a configuração do PostgreSQL, o provisionamento do administrador
descartável e a execução pelo Maven ou IntelliJ.

No ambiente privado do Postman, defina `baseUrl` (normalmente
`http://localhost:8080`), `adminLogin` e `adminPassword`. O administrador
deve estar ativo no banco da demonstração. Mantenha **Keep variable values**
ativo quando executar pastas separadamente no Collection Runner.

## Ordem de apresentação

| Cenário | Pastas em ordem |
|---|---|
| Disponibilidade e OpenAPI | **01 → 14**. Ambas podem ser executadas separadamente. |
| Autenticação, cadastro e estoque | **02.01 → 03 → 04 → 05 → 06 → 07 → 13.01**. A primeira requisição de 04 inicializa as fixtures compartilhadas. |
| Pessoas, clientes, colaboradores e vendas | **02.01 → 08 → 09 → 10 → 11**. Execute 08 do início para criar as pessoas e 11 do início para preparar o catálogo da venda. |
| Contas e permissões | **02.01 → 12 → 13.02**. Para combinar com a demonstração comercial, execute 02.01 uma vez e mantenha as variáveis dessa execução. |
| Sessões e tokens (Aula 16) | **02.02 → 15**. Mostra duas rotações, replay de R1, revogação de R3, logout local e global, isolamento e entradas inválidas. |
| Proteção do login e auditoria (Aula 17) | **02.02 → 16**. Para apresentar também a Aula 16 com as mesmas contas, execute **02.02 → 15 → 16**. |

A pasta **02.02** espera `200, 201, 201, 201, 201, 200`. A pasta **16** espera
sete `401` genéricos, dois `200` do administrador e um `403` da operadora.
Para repetir a Aula 17, recomece por **02.02**, que gera um novo par de
contas. A consulta de auditoria pode incluir eventos de rodadas anteriores.
O [roteiro SQL](../docs/aula17/persistencia.md#consultas-somente-leitura)
explica como conferir o contador e os eventos de uma fixture específica.

Os cadastros usados exclusivamente na venda, as consultas que dependem das
duas vendas e as verificações de estoque e histórico do cenário ficam dentro
de **11**. Isso preserva a ordem de captura de IDs, inclusão e remoção de
itens, finalização, cancelamento e paginação. Os testes de negação do operador
permanecem imediatamente antes da operação correspondente do administrador.

## Encerramento e cenários isolados

A pasta **17** fica fora da apresentação normal. Em banco descartável, execute
**17.01** somente depois de **13.01** e **17.03** somente depois das Aulas 16 e
17. Para executar uma dessas subpastas, defina `executarLimpeza=true` no
ambiente privado. Desative a opção depois. **17.01** exclui apenas o
instrumento e as categorias criados nesse fluxo. **17.03** encerra sessões,
bloqueia as operadoras descartáveis e inativa as pessoas dessas contas.

**17.02** preserva os dois testes do último administrador. A opção
`lastAdminScenarioReady` fica desativada por padrão. O cenário exige um banco
descartável exclusivo e a [preparação específica da Aula 14](../docs/aula14/POSTMAN.md#experimento-de-último-administrador).

As coleções originais das Aulas 07, 10, 12, 13, 14 e 16 continuam em
`docs/`, incluindo a pasta da Aula 17 na coleção da Aula 16. Os cenários
repetidos nas originais usam na coleção unificada a versão com o contrato
atual da API. O fluxo histórico de HTTP Basic pode ser consultado na
coleção da Aula 12. O teste de rejeição de Basic permanece na pasta 03.

## Validação da coleção unificada

Em 29/11/2026, o Newman 6.2.3 executou as **205 requisições** da coleção
contra a API iniciada pelo Maven no profile `dev`. O PostgreSQL usou o
banco descartável `instrumento2026_postman_final`, confirmado vazio antes
da inicialização. O Liquibase aplicou 47 changeSets. A API e o PostgreSQL
isolados usaram as portas 18017 e 55417 durante a validação.

A sequência **02.02 → 15 → 16** foi repetida no mesmo banco com novos logins
e com valores antigos de propósito no ambiente. Em cada execução, o banco
confirmou cinco falhas, uma ativação de bloqueio, uma recusa com a senha
correta e uma falha para o login inexistente. A pasta 17 pulou todas as
requisições com as opções padrão. Após habilitação no banco descartável,
passaram a limpeza e as duas verificações do último administrador, ambas
com `400` e com o administrador ainda ativo.

O Newman registrou **252 chamadas HTTP**, incluindo 44 requisições da segunda
rodada e três consultas auxiliares de CPF, e **813 asserções aprovadas**,
com zero falhas. A interface gráfica do Postman não foi executada nessa
validação.
