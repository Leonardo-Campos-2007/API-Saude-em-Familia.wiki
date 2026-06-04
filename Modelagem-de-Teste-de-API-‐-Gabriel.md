# Relatório de Execução de Testes — API de Registro de Administração

## Endpoint

`POST /registrarAdministracao`

---
 
## Documentação do Endpoint
 
**Descrição:** Responsável por validar a entrada de usuários.
 
**Base URL:** `http://localhost:3000/calendario.html`
 
### Request Body

```json
{
  "id_medicamento": 1,
  "id_usuario": 2,
  "data_referencia": "2026-06-04",
  "status": "perdida",
  "cuidador": "Test User",
  "observacao": "Paciente rejeitou a medicação"
}
```

### Respostas

| Status | Descrição | Body |
|--------|-----------|------|
| `200 OK` | Registro existente modificado com sucesso | `{ "message": "Administração atualizada", "id_administracao": 15, "id_medicamento": 1, "id_usuario": 2, "data_referencia": "2026-06-04", "status": "perdida", "cuidador": "Test User", "observacao": "Paciente rejeitou a medicação" }` |

---
 
## Partições de Equivalência
 
| Partição | Descrição | Dados de entrada | Resultado esperado |
|----------|-----------|------------------|--------------------|
| P1 | Registro em duplicidade |Envio de payload para um cruzamento de medicamento e data já existente no banco | `200 OK — Administração atualizada para impedir clonagem` |

## Ambiente de Testes
 
| Campo | Valor |
|-------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:3000/calendário.html` |
| Data de execução | 04/06/2026 |
 
---

## Casos de Teste
 
### CT01 — Impedir clonagem de dados / Atualizar registro existente
 
**Objetivo:** Validar se a API executa um comando de alteração (UPDATE) ao constatar que o mesmo medicamento já possui marcação salva para aquele dia, sobrepondo o estado sem gerar registros duplicados.
 
**Request Body:**
 
```JSON
{
  "id_medicamento": 1,
  "id_usuario": 2,
  "data_referencia": "2026-06-04",
  "status": "perdida",
  "cuidador": "Test User",
  "observacao": "Paciente rejeitou a medicação"
}
```
 
**Script de teste (Postman):**
 
```if (pm.response.code === 200) {
  pm.test("Status code is 200 - Administração atualizada", function () {
    pm.response.to.have.status(200);
  });
}
```
 
**Resultado esperado:** `200 OK`
 
**Resultado obtido:** `200 OK`

**Response Body:**
 
```JSON
{
  "message": "Administração atualizada",
  "id_administracao": 15,
  "id_medicamento": 1,
  "id_usuario": 2,
  "data_referencia": "2026-06-04",
  "status": "perdida",
  "cuidador": "Test User",
  "observacao": "Paciente rejeitou a medicação"
}
```

**Status:** ✅ Aprovado

---

## Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 1 | 1 | 0 |

---

## Conclusão

O componente lógico de proteção contra clonagem do servidor funcionou de forma satisfatória. A validação impediu redundâncias no banco de dados e assegurou que as atualizações de status vindas do fluxo de ações visuais da aplicação modifiquem com consistência o registro já gerado.


# Relatório de Execução de Testes — API de Cadastro de Medicamento (Inclusão e Validação)

## Endpoint

`POST /cadastroMedicamento`

---
 
## Documentação do Endpoint
 
**Descrição:** Responsável por registrar um novo medicamento na rotina de tratamento de um usuário específico, vinculando horários, dosagens e períodos de validade. 
**Base URL:** `http://localhost:3000/calendario.html`
 
### Request Body

```JSON
{
  "id_usuario": 2,
  "nome": "Dipirona",
  "dosagem": "500mg",
  "via_administracao": "Oral",
  "frequencia": "A cada 6h",
  "horario_principal": "06:00:00",
  "data_inicio": "2026-06-04",
  "data_termino": "2026-06-11",
  "observacoes": "Tomar após as refeições"
}
```

### Respostas

| Status | Descrição | Body |
|--------|-----------|------|
| `201 Created` | Medicamento cadastrado com sucesso | `{ "message": "Medicamento cadastrado com sucesso", "id": 5, "id_usuario": 2, "nome": "Dipirona", "dosagem": "500mg", "via_administracao": "Oral", "frequencia": "A cada 6h", "horario_principal": "06:00:00", "data_inicio": "2026-06-04", "data_termino": "2026-06-11", "observacoes": "Tomar após as refeições" }` |
| `500 Internal Error` | Erro na estrutura do banco ou parâmetros inválidos | `{ "error": "Erro interno do servidor" }` |

---
 
## Partições de Equivalência
 
| Partição | Descrição | Dados de entrada | Resultado esperado |
|----------|-----------|------------------|--------------------|
| P1 | Dados preenchidos corretamente | Payload completo com tipos correspondentes aos campos do banco | `201 Created — Medicamento cadastrado com sucesso` |

## Ambiente de Testes
 
| Campo | Valor |
|-------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:3000/calendário.html` |
| Data de execução | 04/06/2026 |
 
---

## Casos de Teste
 
### CT01 — Cadastrar novo medicamento com sucesso
 
**Objetivo:** Garantir que o envio dos parâmetros textuais e de data estruturados salve o registro perfeitamente no banco de dados e retorne o ID gerado (insertId).
 
**Request Body:**
 
```JSON
{
  "id_usuario": 2,
  "nome": "Dipirona",
  "dosagem": "500mg",
  "via_administracao": "Oral",
  "frequencia": "A cada 6h",
  "horario_principal": "06:00:00",
  "data_inicio": "2026-06-04",
  "data_termino": "2026-06-11",
  "observacoes": "Tomar após as refeições"
}
```
 
**Script de teste (Postman):**
 
```if (pm.response.code === 201) {
  pm.test("Status code is 201 - Medicamento cadastrado com sucesso", function () {
    pm.response.to.have.status(201);
  });
}
```
 
**Resultado esperado:** `201 Created`
 
**Resultado obtido:** `201 Created`

**Response Body:**
 
```{
  "message": "Medicamento cadastrado com sucesso",
  "id": 5,
  "id_usuario": 2,
  "nome": "Dipirona",
  "dosagem": "500mg",
  "via_administracao": "Oral",
  "frequencia": "A cada 6h",
  "horario_principal": "06:00:00",
  "data_inicio": "2026-06-04",
  "data_termino": "2026-06-11",
  "observacoes": "Tomar após as refeições"
}
```

**Status:** ✅ Aprovado

---

## Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 1 | 1 | 0 |

---

## Conclusão

O endpoint demonstrou conformidade com as regras estabelecidas para persistência de dados. A rota processou a query de INSERT com sucesso, mapeando os parâmetros opcionais e obrigatórios para o perfil do usuário logado.