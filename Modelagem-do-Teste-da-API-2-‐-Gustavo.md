***
# Documentação da Modelagem do Teste da API — Cadastro de Medicamento
***
## Endpoint:
### POST /cadastroMedicamento
## Descrição:
**Realiza o cadastro de um novo medicamento vinculado a um usuário no sistema.**
***

## Requisição:

### URL: http://localhost:3000/cadastroMedicamento

### Headers:

| Key          | Value            |
|--------------|------------------|
| Content-Type | application/json |

### Body:

| Campo              | Tipo   | Obrigatório | Descrição                        |
|--------------------|--------|-------------|----------------------------------|
| `id_usuario`       | int    | Sim         | ID do usuário                    |
| `nome`             | string | Sim         | Nome do medicamento              |
| `dosagem`          | string | Sim         | Dosagem do medicamento           |
| `via_administracao`| string | Sim         | Via de administração             |
| `frequencia`       | string | Sim         | Frequência de uso                |
| `horario_principal`| string | Sim         | Horário principal de administração |
| `data_inicio`      | date   | Sim         | Data de início do uso            |
| `data_termino`     | date   | Não         | Data de término do uso           |
| `observacoes`      | string | Não         | Observações adicionais           |

### Exemplo de Body:
```json
{
  "id_usuario": 1,
  "nome": "Paracetamol",
  "dosagem": "500mg",
  "via_administracao": "oral",
  "frequencia": "8h",
  "horario_principal": "08:00",
  "data_inicio": "2025-06-01",
  "data_termino": "2025-12-01",
  "observacoes": "Tomar após as refeições"
}
```

***

## Respostas:

### 201 — Cadastrado com sucesso
```json
{
  "message": "Medicamento cadastrado com sucesso",
  "id": 1,
  "id_usuario": 1,
  "nome": "Paracetamol",
  "dosagem": "500mg",
  "via_administracao": "oral",
  "frequencia": "8h",
  "horario_principal": "08:00",
  "data_inicio": "2025-06-01",
  "data_termino": "2025-12-01",
  "observacoes": "Tomar após as refeições"
}
```

### 500 — Erro interno do servidor
```json
{
  "error": "Erro interno do servidor"
}
```