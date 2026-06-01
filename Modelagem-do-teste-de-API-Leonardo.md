# Relatório de Execução de Testes — API de Validação de Usuário
 
## Endpoint
 
`POST /validarLogin`
 
---
 
## Documentação do Endpoint
 
**Descrição:** Responsável por validar a entrada de usuários.
 
**Base URL:** `http://localhost:3000/validarLogin`
 
### Request Body
 
```json
{
  "email": "x@gmail.com",
  "senha": "XXXXXXXX"
}
```
 
### Respostas
 
| Status | Descrição | Body |
|--------|-----------|------|
| `200 OK` | Credenciais válidas | `{ "message": "Login realizado com sucesso", "id_usuario": 2, "nome": "Test User", "email": "testuser@example.com" }` |
| `401 Unauthorized` | Email ou senha inválidos | `{ "message": "Email ou senha incorretos" }` |
 
---
 
## Partições de Equivalência
 
| Partição | Descrição | Dados de entrada | Resultado esperado |
|----------|-----------|------------------|--------------------|
| P1 | Credencial inexistente | Dados que não estão no banco | `401 Unauthorized` — Credenciais inválidas |
| P2 | Credencial existente | Dados que estão no banco | `200 OK` — Login realizado com sucesso |
 
---
 
## Ambiente de Testes
 
| Campo | Valor |
|-------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:3000/validarLogin` |
| Data de execução | 01/06/2026 |
 
---
 
## Casos de Teste
 
### CT01 — Barrar dados inválidos
 
**Objetivo:** Garantir que credenciais inexistentes no banco são rejeitadas com status 401.
 
**Request Body:**
 
```json
{
  "email": "leo@gmail.com",
  "password": "12345"
}
```
 
**Script de teste (Postman):**
 
```javascript
else if (pm.response.code === 401) {
  pm.test("Status code is 401 - Credenciais inválidas", function () {
    pm.response.to.have.status(401);
  });
}
```
 
**Resultado esperado:** `401 Unauthorized`
 
**Resultado obtido:** `401 Unauthorized`
 
**Response Body:**
 
```json
{
  "message": "Email ou senha incorretos"
}
```
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — Aprovar dados válidos
 
**Objetivo:** Garantir que credenciais existentes no banco liberam acesso com status 200.
 
**Request Body:**
 
```json
{
  "email": "testuser@example.com",
  "senha": "senha123"
}
```
 
**Script de teste (Postman):**
 
```javascript
if (pm.response.code === 200) {
  pm.test("Status code is 200 - Login realizado com sucesso", function () {
    pm.response.to.have.status(200);
  });
}
```
 
**Resultado esperado:** `200 OK`
 
**Resultado obtido:** `200 OK`
 
**Response Body:**
 
```json
{
  "message": "Login realizado com sucesso",
  "id_usuario": 2,
  "nome": "Test User",
  "email": "testuser@example.com"
}
```
 
**Status:** ✅ Aprovado
 
---
 
## Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |
 
---
 
## Conclusão
 
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.



# Relatório de Execução de Testes — API de Cadastro de Usuário
 
## Endpoint
 
`POST /cadastroUser`
 
---
 
## Documentação do Endpoint
 
**Descrição:** Responsável por cadastrar novos usuários.
 
**Base URL:** `http://localhost:3000/cadastroUser`
 
### Request Body
 
```json
{
  "nome": "string",
  "email": "x@exemplo.com",
  "senha": "XXXXXXXX"
}
```
 
### Respostas
 
| Status | Descrição | Body |
|--------|-----------|------|
| `201 Created` | Usuário cadastrado com sucesso | `{ "message": "Usuário cadastrado com sucesso", "id": 3, "nome": "Leo", "email": "leo@example.com" }` |
| `409 Conflict` | Nome ou email já cadastrado | `{ "error": "Nome ou email já cadastrado" }` |
 
---
 
## Partições de Equivalência
 
| Partição | Descrição | Dados de entrada | Resultado esperado |
|----------|-----------|------------------|--------------------|
| P1 | Credencial já existente | Nome ou email já cadastrado no banco | `409 Conflict` — Conflito de nome ou email |
| P2 | Credencial nova | Dados ainda não cadastrados no banco | `201 Created` — Usuário cadastrado com sucesso |
 
---
 
## Ambiente de Testes
 
| Campo | Valor |
|-------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:3000/cadastroUser` |
| Data de execução | 01/06/2026 |
 
---
 
## Casos de Teste
 
### CT01 — Barrar cadastro duplicado
 
**Objetivo:** Garantir que nome ou email já existente no banco é rejeitado com status 409.
 
**Request Body:**
 
```json
{
  "nome": "Test User",
  "email": "testuser@example.com",
  "senha": "senha123"
}
```
 
**Script de teste (Postman):**
 
```javascript
else if (pm.response.code === 409) {
  pm.test("Status code is 409 - Conflito de nome ou email", function () {
    pm.response.to.have.status(409);
  });
}
```
 
**Resultado esperado:** `409 Conflict`
 
**Resultado obtido:** `409 Conflict`
 
**Response Body:**
 
```json
{
  "error": "Nome ou email já cadastrado"
}
```
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — Cadastrar novo usuário
 
**Objetivo:** Garantir que dados novos são persistidos com sucesso e retornam status 201.
 
**Request Body:**
 
```json
{
  "nome": "Leo",
  "email": "leo@example.com",
  "senha": "leonardo"
}
```
 
**Script de teste (Postman):**
 
```javascript
if (pm.response.code === 201) {
  pm.test("Status code is 201 - Usuário cadastrado com sucesso", function () {
    pm.response.to.have.status(201);
  });
}
```
 
**Resultado esperado:** `201 Created`
 
**Resultado obtido:** `201 Created`
 
**Response Body:**
 
```json
{
  "message": "Usuário cadastrado com sucesso",
  "id": 3,
  "nome": "Leo",
  "email": "leo@example.com"
}
```
 
**Status:** ✅ Aprovado
 
---
 
## Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |
 
---
 
## Conclusão
 
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.