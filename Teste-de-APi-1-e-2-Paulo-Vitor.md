TESTES DE API 1 NO POSTMAN

<img width="629" height="226" alt="{28B10DB5-0EB6-4A30-A0A1-6847072E6159}" src="https://github.com/user-attachments/assets/5db632a7-ccfb-4e82-8e82-4623753e1c47" />

Técnica utilizada:
Partição de equivalência

Documentação do Endpoint

Cadastar usuario

Metodo
Post

Ponto final
/users

URL
http://localhost:8080/usuarios

Exemplo de Requisição
POST /usuarios

Corpo
{
  "name": "Paulo Rabelo",
  "job": "QA Engineer"
}

Descrição:
Cadastra um novo usuário no sistema.

Script Implementado
pm.test("Status code é 201 - Created", function () {
    pm.response.to.have.status(201);
});

pm.test("Tempo de resposta menor que 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});

pm.test("Resposta está em formato JSON", function () {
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
    console.log("ID do usuário salvo:", jsonData.id);
}


----------------------------------------------
TESTES DE API 2 NO POSTMAN

<img width="721" height="166" alt="{79F21823-6C02-4F1D-9EDB-EB0F39CFD013}" src="https://github.com/user-attachments/assets/5279b249-d5ae-4953-bfd0-905bd671d232" />

Documentação do Endpoint

Listar Usuários

Método
GET

Ponto final
/usuarios

URL
http://localhost:8080/usuarios

Descrição
Retorna informações básicas dos usuários cadastrados na API.

Script Implementado

pm.test("Status code é 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Tempo de resposta é menor que 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});

pm.test("Resposta possui a propriedade 'data' como array", function () {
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
    pm.expect(jsonData, "Corpo da resposta deve ser um objeto").to.be.an('object');
    pm.expect(jsonData, "Resposta deve conter a propriedade 'data'").to.have.property('data');
    pm.expect(jsonData.data, "'data' deve ser um array").to.be.an('array');
    pm.expect(jsonData.data.length, "'data' não deve estar vazio").to.be.above(0);

    jsonData.data.forEach(function (user) {
        pm.expect(user).to.have.property('id');
        pm.expect(user).to.have.property('email');
        pm.expect(user).to.have.property('first_name');
        pm.expect(user).to.have.property('last_name');
        pm.expect(user).to.have.property('avatar');
    });
});

