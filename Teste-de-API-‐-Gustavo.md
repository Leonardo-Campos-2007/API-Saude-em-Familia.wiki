# **Técnica utilizada: Tabela de Decisão**

***

## # Endpoint: /agenda/:id_usuario

***

## Condições:

* C1. Parâmetro mes presente e no formato YYYY-MM
>
* C2. id_usuario existe no banco com medicamentos cadastrados
>
* C3. Medicamentos ativos no mês consultado

***

## Casos de Teste:

### CT01 — mes ausente ou inválido

* Entrada: GET /agenda/1 (sem ?mes) ou ?mes=06-2025
>
* Esperado: 400 + { "error": "Parâmetro ?mes=YYYY-MM obrigatório." }

### CT02 — Usuário sem medicamentos cadastrados

* Entrada: GET /agenda/999?mes=2025-06 (id inexistente)
>
* Esperado: 200 + { "mes": "2025-06", "registros": [] }

### CT03 — Usuário com medicamentos, mas nenhum ativo no mês

* Entrada: GET /agenda/1?mes=2020-01 (mês anterior ao início dos medicamentos)
>
* Esperado: 200 + { "mes": "2020-01", "registros": [] }

### CT04 — Usuário com medicamentos ativos no mês

* Entrada: GET /agenda/1?mes=2025-06
>
* Esperado: 200 + { "mes": "2025-06", "registros": [{ ... }] }

***


## Tabela de Decisão:

<img width="909" height="155" alt="image" src="https://github.com/user-attachments/assets/2c1d5117-c9ee-4d0d-b455-8467b4710cb0" />

***




