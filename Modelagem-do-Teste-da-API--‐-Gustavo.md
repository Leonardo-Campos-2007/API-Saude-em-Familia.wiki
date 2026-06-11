***
# Documentação da Modelagem de Teste API — Agenda de Medicamentos
***
## Endpoint:
### GET /agenda/:id_usuario
## Descrição:
**Retorna os medicamentos ativos de um usuário em um determinado mês, incluindo o status de administração de cada um.**
***

## Requisição:

### URL:
### Parâmetros:

| Tipo  | Nome         | Descrição                             | Exemplo    |
|-------|--------------|---------------------------------------|------------|
| Path  | `id_usuario` | ID do usuário                         | `1`        |
| Query | `mes`        | Mês de referência no formato YYYY-MM  | `2025-06`  |

### Headers:

| Key          | Value            |
|--------------|------------------|
| Content-Type | application/json |

***

## Respostas:

### 200 — Sucesso
```json
{
  "mes": "2025-06",
  "registros": [
    {
      "id_medicamento": 1,
      "nome": "Paracetamol",
      "dosagem": "500mg",
      "horario_principal": "08:00",
      "data_inicio": "2025-05-01",
      "data_termino": null,
      "data_referencia": "2025-06-01",
      "adm_status": "tomado"
    }
  ]
}
```

### 200 — Sem registros
```json
{
  "mes": "2025-06",
  "registros": []
}
```

### 400 — Parâmetro `mes` ausente ou inválido
```json
{
  "error": "Parâmetro ?mes=YYYY-MM obrigatório."
}
```

### 500 — Erro interno
```json
{
  "error": "Erro interno do servidor"
}
```