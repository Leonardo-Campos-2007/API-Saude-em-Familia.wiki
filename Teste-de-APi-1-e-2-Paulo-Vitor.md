TESTES DE API 1 NO POSTMAN

<img width="629" height="226" alt="{28B10DB5-0EB6-4A30-A0A1-6847072E6159}" src="https://github.com/user-attachments/assets/5db632a7-ccfb-4e82-8e82-4623753e1c47" />

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pergunta 1 – Modelagem do Teste de API</h1><h2>Modelagem de Teste de API — Partição de Equivalência</h2><h3>Endpoint</h3><p>POST /usuarios</p><h3>Técnica Utilizada</h3><p>Partição de Equivalência</p><h3>Partições de Equivalência – Cadastro de Usuários</h3>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Dados inválidos | Nome ou cargo não informado | Erro de validação
P2 | Dados válidos | Nome e cargo preenchidos corretamente | Usuário cadastrado com sucesso
P3 | Estrutura da resposta | Retorno contém os campos obrigatórios | Estrutura correta da API

<h2>Casos de Teste</h2><h3>CT01 — Partição P2: Cadastro com dados válidos</h3><h4>Requisição</h4><pre><code class="language-json">{
  "nome": "Paulo Rabelo",
  "job": "QA Engineer"
}
</code></pre><h4>Resultado Esperado</h4><ul><li><p>Status Code: 201</p></li><li><p>Usuário criado com sucesso</p></li><li><p>Retorno dos campos id, name, job e createdAt</p></li></ul><hr><h3>CT02 — Partição P3: Validação da estrutura da resposta</h3><h4>Resultado Esperado</h4><p>A resposta deve conter:</p><ul><li><p>id</p></li><li><p>name</p></li><li><p>job</p></li><li><p>createdAt</p></li></ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pergunta 2 – Documentação do Endpoint</h1><h2>Documentação da API — Cadastro de Usuário</h2><h3>Endpoint</h3><p>POST /usuarios</p><h3>URL</h3><p><a href="http://localhost:8080/usuarios">http://localhost:8080/usuarios</a></p><h3>Descrição</h3><p>Responsável pelo cadastro de novos usuários no sistema.</p><h2>Requisição</h2><h3>Headers</h3>
Key | Value
-- | --
Content-Type | application/json

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pergunta 3 e 4 – Implementação e Relatório de Teste</h1><h2>Implementação no Postman</h2><h3>Requisição</h3><p>POST <a href="http://localhost:8080/usuarios">http://localhost:8080/usuarios</a></p><h3>Headers</h3>
Key | Value
-- | --
Content-Type | application/json

<h2>Conclusão</h2><p>O endpoint POST /usuarios apresentou comportamento conforme esperado. Todos os testes executados no Postman foram aprovados, validando o código de status, tempo de resposta, formato JSON e presença dos campos obrigatórios retornados pela API.</p></body></html><!--EndFragment-->
</body>
</html># Pergunta 3 e 4 – Implementação e Relatório de Teste

## Implementação no Postman

### Requisição

POST http://localhost:8080/usuarios

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Body

```json
{
  "nome": "Paulo Rabelo",
  "job": "QA Engineer"
}
```

## Script de Teste

```javascript
pm.test("Status code é 201 - Created", function () {
    pm.response.to.have.status(201);
});

pm.test("Tempo de resposta menor que 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});

pm.test("A resposta está no formato JSON", function () {
    pm.response.to.be.json;
});

pm.test("Resposta contém campo 'id'", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("id");
});

pm.test("Resposta contém campo 'name'", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("name");
    pm.expect(jsonData.name).to.eql("Paulo Rabelo");
});

pm.test("Resposta contém campo 'job'", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("job");
    pm.expect(jsonData.job).to.eql("QA Engineer");
});

pm.test("Resposta contém campo 'createdAt'", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("createdAt");
});

var jsonData = pm.response.json();

if (jsonData.id) {
    pm.collectionVariables.set("userId", jsonData.id);
}
```

# Relatório de Execução de Testes

## Endpoint Testado

POST /usuarios

## Ambiente de Testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Localhost             |
| Base URL         | http://localhost:8080/ |
| Data da Execução | 01/06/2026            |

## CT01 – Cadastro com Dados Válidos

Resultado esperado:

201 – Created

Resultado obtido:

201 – Created

Status:

Aprovado

## CT02 – Validação da Estrutura da Resposta

Resultado esperado:

Presença dos campos id, name, job e createdAt.

Resultado obtido:

Todos os campos obrigatórios encontrados.

Status:

Aprovado

## CT03 – Validação do Tempo de Resposta

Resultado esperado:

Tempo inferior a 2000ms.

Resultado obtido:

Tempo dentro do limite estabelecido.

Status:

Aprovado

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 7               | 7         | 0          |

## Conclusão

O endpoint POST /usuarios apresentou comportamento conforme esperado. Todos os testes executados no Postman foram aprovados, validando o código de status, tempo de resposta, formato JSON e presença dos campos obrigatórios retornados pela API.


----------------------------------------------
TESTES DE API 2 NO POSTMAN

<img width="721" height="166" alt="{79F21823-6C02-4F1D-9EDB-EB0F39CFD013}" src="https://github.com/user-attachments/assets/5279b249-d5ae-4953-bfd0-905bd671d232" />

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pergunta 5 – Modelagem do Teste de API</h1><h2>Modelagem de Teste de API — Partição de Equivalência</h2><h3>Endpoint</h3><p>GET /usuarios</p><h3>Técnica Utilizada</h3><p>Partição de Equivalência</p><h3>Partições de Equivalência – Listagem de Usuários</h3>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Lista vazia | Nenhum usuário cadastrado | Array vazio
P2 | Lista com usuários | Existem usuários cadastrados | Retorno dos usuários
P3 | Estrutura válida | Resposta possui paginação e dados | Estrutura correta da API

<h2>Casos de Teste</h2><h3>CT01 — Partição P2: Lista com usuários</h3><p>Resultado esperado:</p><p>A API deve retornar status 200 e uma lista de usuários cadastrados.</p><h3>CT02 — Partição P3: Estrutura válida</h3><p>Resultado esperado:</p><p>A resposta deve conter os campos:</p><ul><li><p>page</p></li><li><p>per_page</p></li><li><p>total</p></li><li><p>total_pages</p></li><li><p>data</p></li></ul><h3>CT03 — Validação dos usuários retornados</h3><p>Resultado esperado:</p><p>Cada usuário deve possuir os campos:</p><ul><li><p>id</p></li><li><p>email</p></li><li><p>first_name</p></li><li><p>last_name</p></li><li><p>avatar</p></li></ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pergunta 6 – Documentação do Endpoint</h1><h2>Documentação da API — Listar Usuários</h2><h3>Endpoint</h3><p>GET /usuarios</p><h3>URL</h3><p><a href="http://localhost:8080/usuarios">http://localhost:8080/usuarios</a></p><h3>Descrição</h3><p>Retorna informações básicas dos usuários cadastrados na API.</p><h2>Requisição</h2><h3>Headers</h3><p>Content-Type: application/json</p><h3>Body</h3><p>Não possui corpo na requisição GET.</p><h2>Resposta de Sucesso</h2><h3>200 – OK</h3><pre><code class="language-json">{
  "page": 1,
  "per_page": 6,
  "total": 12,
  "total_pages": 2,
  "data": [
    {
      "id": 1,
      "email": "usuario@email.com",
      "first_name": "Paulo",
      "last_name": "Rabelo",
      "avatar": "https://exemplo.com/avatar.jpg"
    }
  ]
}
</code></pre><h2>Campos Retornados</h2>
Campo | Tipo | Descrição
-- | -- | --
page | Integer | Página atual
per_page | Integer | Quantidade por página
total | Integer | Total de usuários
total_pages | Integer | Total de páginas
data | Array | Lista de usuários

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pergunta 7 e 8 – Implementação e Relatório de Teste</h1><h2>Implementação no Postman</h2><h3>Requisição</h3><p>GET <a href="http://localhost:8080/usuarios">http://localhost:8080/usuarios</a></p><h3>Headers</h3>
Key | Value
-- | --
Content-Type | application/json

<h2>Conclusão</h2><p>O endpoint GET /usuarios apresentou comportamento conforme esperado. Todos os testes executados no Postman foram aprovados, validando código de status, tempo de resposta, estrutura da resposta, paginação e dados dos usuários retornados pela API.</p></body></html><!--EndFragment-->
</body>
</html># Pergunta 7 e 8 – Implementação e Relatório de Teste

## Implementação no Postman

### Requisição

GET http://localhost:8080/usuarios

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

## Script de Teste

```javascript
pm.test("Código de status é 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Tempo de resposta é menor que 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});

pm.test("A resposta possui a propriedade 'data' como array", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('data');
    pm.expect(jsonData.data).to.be.an('array');
});

pm.test("Resposta possui campos de paginação", function () {
    const jsonData = pm.response.json();

    pm.expect(jsonData).to.have.property('page');
    pm.expect(jsonData).to.have.property('per_page');
    pm.expect(jsonData).to.have.property('total');
    pm.expect(jsonData).to.have.property('total_pages');
});

pm.test("Cada usuário possui as propriedades esperadas", function () {

    const jsonData = pm.response.json();

    pm.expect(jsonData).to.have.property('data');
    pm.expect(jsonData.data).to.be.an('array');
    pm.expect(jsonData.data.length).to.be.above(0);

    jsonData.data.forEach(function(user){

        pm.expect(user).to.have.property('id');
        pm.expect(user).to.have.property('email');
        pm.expect(user).to.have.property('first_name');
        pm.expect(user).to.have.property('last_name');
        pm.expect(user).to.have.property('avatar');

    });

});
```

# Relatório de Execução de Testes

## Endpoint Testado

GET /usuarios

## Ambiente de Testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Localhost             |
| Base URL         | http://localhost:8080/ |
| Data da Execução | 01/06/2026            |

## CT01 – Retorno da Lista de Usuários

Resultado esperado:

200 – OK

Resultado obtido:

200 – OK

Status:

Aprovado

## CT02 – Validação dos Campos de Paginação

Resultado esperado:

Presença dos campos page, per_page, total e total_pages.

Resultado obtido:

Todos os campos encontrados.

Status:

Aprovado

## CT03 – Validação dos Usuários Retornados

Resultado esperado:

Cada usuário deve possuir id, email, first_name, last_name e avatar.

Resultado obtido:

Todos os registros possuem os campos obrigatórios.

Status:

Aprovado

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 5               | 5         | 0          |

## Conclusão

O endpoint GET /usuarios apresentou comportamento conforme esperado. Todos os testes executados no Postman foram aprovados, validando código de status, tempo de resposta, estrutura da resposta, paginação e dados dos usuários retornados pela API.


