---

# Endpoint: /cadastroMedicamento

---

## Técnica: Particionamento de Equivalência

---

## Partições:

- P1. Todos os campos preenchidos corretamente (incluindo opcionais)

- P2. Apenas campos obrigatórios preenchidos (opcionais ausentes)

- P3. Campo obrigatório ausente

---

## Casos de Teste:

### CT01 — Cadastro completo com todos os campos

- Entrada:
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
- Esperado: 201 + { "message": "Medicamento cadastrado com sucesso" }

### CT02 — Cadastro sem campos opcionais

- Entrada:
```json
{
  "id_usuario": 1,
  "nome": "Paracetamol",
  "dosagem": "500mg",
  "via_administracao": "oral",
  "frequencia": "8h",
  "horario_principal": "08:00",
  "data_inicio": "2025-06-01"
}
```
- Esperado: 201 + { "message": "Medicamento cadastrado com sucesso" }

### CT03 — Campo obrigatório ausente (nome)

- Entrada:
```json
{
  "id_usuario": 1,
  "dosagem": "500mg",
  "via_administracao": "oral",
  "frequencia": "8h",
  "horario_principal": "08:00",
  "data_inicio": "2025-06-01"
}
```
- Esperado: 500 + { "error": "Erro interno do servidor" }

---