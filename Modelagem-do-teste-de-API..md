# TESTES DE API NO POSTMAN

![Teste API](https://github.com/user-attachments/assets/e0649ddb-d7cf-433f-809c-e4c2945ab39e)

# Documentação do Endpoint

## Listar Usuário

### Método

```http
GET
```

### Endpoint

```http
/usuarios
```

### URL

```http
http://localhost:8080/usuarios
```

### Descrição

Retorna informações básicas para teste da API.

---

# Exemplo de Requisição

```http
GET /usuarios
```

---

# Resposta Esperada

## Status

```http
200 OK
```

## Body

```json
{
    "mensagem": "API funcionando",
    "nome": "Leonardo",
    "email": "leonardo@gmail.com"
}
```

---

# Campos da Resposta

| Campo     | Tipo   | Descrição            |
|----------|--------|----------------------|
| mensagem | String | Status da API        |
| nome     | String | Nome do usuário      |
| email    | String | Email do usuário     |

---

# Implementação dos Testes no Postman

## Objetivo dos Testes

Validar:

- Status HTTP da resposta
- Tempo de resposta da API
- Formato JSON da resposta
- Existência do campo `mensagem`

---

# Script Implementado

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response time is less than 1000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(1000);
});

pm.test("Response body is valid JSON", function () {
    pm.response.to.be.json;
});

pm.test("Response body contains 'mensagem' field", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('mensagem');
});
```

---

# Descrição dos Testes

| Teste | Objetivo |
|---|---|
| Status code is 200 | Verifica se a API respondeu com sucesso |
| Response time is less than 1000ms | Valida performance da requisição |
| Response body is valid JSON | Confirma que a resposta está em JSON |
| Response body contains 'mensagem' field | Verifica existência do campo `mensagem` |

---

# Resultado Esperado no Postman

```text
PASS
✓ Status code is 200
✓ Response time is less than 1000ms
✓ Response body is valid JSON
✓ Response body contains 'mensagem' field
```

