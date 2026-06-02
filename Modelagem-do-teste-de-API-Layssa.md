# Relatório de Execução de Testes — API de Cadastro de Medicamento

## Endpoint

POST /cadastroMedicamento

---

# Documentação do Endpoint

### Descrição

Responsável por cadastrar medicamentos associados a um usuário.

### Base URL

```
http://localhost:3000/cadastroMedicamento
```

## Request Body

```json
{
  "id_usuario": 1,
  "nome": "Paracetamol",
  "dosagem": "500mg",
  "via_administracao": "Oral",
  "frequencia": "8h",
  "horario_principal": "08:00",
  "data_inicio": "2026-06-01",
  "data_termino": "2026-06-10",
  "observacoes": "Após refeições"
}
```

## Respostas

| Status | Descrição | Body |
|----------|----------|----------|
| 201 Created | Medicamento cadastrado com sucesso | `{ "message": "Medicamento cadastrado com sucesso" }` |
| 500 Internal Server Error | Usuário inexistente ou erro interno | `{ "error": "Erro interno do servidor" }` |

---

# Partições de Equivalência

| Partição | Descrição | Dados de Entrada | Resultado Esperado |
|-----------|-----------|-----------|-----------|
| P1 | Usuário inexistente | id_usuario não cadastrado no banco | 500 Internal Server Error |
| P2 | Usuário válido | id_usuario cadastrado no banco | 201 Created — Medicamento cadastrado com sucesso |

---

# Ambiente de Testes

| Campo | Valor |
|---------|---------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000/cadastroMedicamento |
| Data de execução | 02/06/2026 |

---

# Casos de Teste

## CT01 — Barrar cadastro para usuário inexistente

### Objetivo

Garantir que o sistema não permita cadastrar medicamentos para usuários inexistentes.

### Request Body

```json
{
  "id_usuario": 999999,
  "nome": "Paracetamol"
}
```

### Script de teste (Postman)

```javascript
pm.test("Status code deve ser 500", function () {
    pm.response.to.have.status(500);
});

pm.test("Mensagem de erro", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Erro interno do servidor");
});
```

### Resultado

| Item | Valor |
|--------|--------|
| Resultado esperado | 500 Internal Server Error |
| Resultado obtido | 500 Internal Server Error |
| Status | ✅ Aprovado |

### Response Body

```json
{
  "error": "Erro interno do servidor"
}
```

### Evidência

**Figura 1 – Execução do endpoint POST /cadastroMedicamento utilizando um id_usuario inexistente.**

A requisição foi enviada com o valor `id_usuario = 999999`, simulando um usuário não cadastrado no banco de dados. O sistema retornou status **500 Internal Server Error** e a mensagem **"Erro interno do servidor"**, conforme esperado para este cenário.

<img width="1425" height="652" alt="Teste-cadastro-medicamento-erro" src="https://github.com/user-attachments/assets/a0e106ab-134d-41e5-818c-1c1e76c57880" />



**Figura 2 – Resultado da execução dos testes automatizados no Postman.**

Os testes validaram:

- Status HTTP igual a 500;
- Mensagem de erro retornada pela API.

Todos os testes foram executados com sucesso, apresentando resultado **2/2 aprovados**.

<img width="1420" height="646" alt="Teste-cadastro-medicamento-erro 1" src="https://github.com/user-attachments/assets/ab3c98bf-3e3d-442c-a9c0-77711cd9eec4" />



---

## CT02 — Cadastrar medicamento com dados válidos

### Objetivo

Garantir que medicamentos sejam cadastrados corretamente quando associados a um usuário existente.

### Request Body

```json
{
  "id_usuario": 1,
  "nome": "Paracetamol",
  "dosagem": "500mg",
  "via_administracao": "Oral",
  "frequencia": "8h",
  "horario_principal": "08:00",
  "data_inicio": "2026-06-01",
  "data_termino": "2026-06-10",
  "observacoes": "Após refeições"
}
```

### Script de teste (Postman)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Medicamento cadastrado com sucesso");
});
```

### Resultado

| Item | Valor |
|--------|--------|
| Resultado esperado | 201 Created |
| Resultado obtido | 201 Created |
| Status | ✅ Aprovado |

### Response Body

```json
{
  "message": "Medicamento cadastrado com sucesso",
  "id": 8,
  "id_usuario": 1,
  "nome": "Paracetamol",
  "dosagem": "500mg",
  "via_administracao": "Oral",
  "frequencia": "8h",
  "horario_principal": "08:00",
  "data_inicio": "2026-06-01",
  "data_termino": "2026-06-10",
  "observacoes": "Após refeições"
}
```

### Evidência

**Figura 1 – Execução do endpoint POST /cadastroMedicamento com dados válidos, retornando status 201 Created e mensagem de sucesso.**

<img width="1422" height="862" alt="Teste-cadastro-medicamentos-sucesso" src="https://github.com/user-attachments/assets/70ce4f6e-e1cb-4885-b0c6-c74a4e8cbede" />


**Figura 2 – Resultado da execução dos testes automatizados no Postman, com 2 testes aprovados.**

<img width="1427" height="771" alt="Teste-cadastro-medicamentos-sucesso 1" src="https://github.com/user-attachments/assets/78b48382-9180-4994-89c2-87cbc5539ccf" />

---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---------|---------|---------|
| 2 | 2 | 0 |

---

# Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint POST /cadastroMedicamento.

Foram validados dois cenários:

1. Tentativa de cadastro para usuário inexistente.
2. Cadastro de medicamento para usuário válido.

Em ambos os casos os resultados obtidos corresponderam aos resultados esperados, não sendo identificadas divergências durante a execução dos testes.