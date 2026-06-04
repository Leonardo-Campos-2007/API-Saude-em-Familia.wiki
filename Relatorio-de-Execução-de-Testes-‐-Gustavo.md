***
# Relatório de Execução de Testes — Agenda de Medicamentos
***

## Endpoint testado:
### GET /agenda/:id_usuario

## Ambiente de testes:
**Ferramenta:** Postman  
**Ambiente:** Local (localhost)  
**Base URL:** http://localhost:3000  
**Data de execução:** 04/06/2026  

***

## Casos de Teste e Evidências:

### CT01 — mes ausente ou inválido
**Resultado esperado:** 400 — Parâmetro ?mes=YYYY-MM obrigatório.  
**Resultado obtido:** 400 — Parâmetro ?mes=YYYY-MM obrigatório.  
**Status: ✅ Aprovado**

<img width="1085" height="740" alt="image" src="https://github.com/user-attachments/assets/6f0e9be5-cefb-4ed6-8b5a-1d68a565e1b1" />

***

### CT02 — Usuário sem medicamentos
**Resultado esperado:** 200 — registros: []  
**Resultado obtido:** 500 — Internal Server Error  
**Status: ❌ Reprovado**

**Evidência da falha:**  
A API retornou erro 500 ao receber um `id_usuario` inexistente (999), em vez de retornar 200 com lista vazia. Isso indica ausência de tratamento para usuários não encontrados no banco de dados.

<img width="1097" height="756" alt="image" src="https://github.com/user-attachments/assets/cb24d9bb-0472-4e0c-b9f7-77c9cfc0f2e8" />


***

### CT03 — Medicamentos sem atividade no mês
**Resultado esperado:** 200 — registros: []  
**Resultado obtido:** 200 — registros: []  
**Status: ✅ Aprovado**

<img width="1094" height="727" alt="image" src="https://github.com/user-attachments/assets/ec342757-8e3f-439f-ae84-4487812a85ad" />

***

### CT04 — Medicamentos ativos no mês
**Resultado esperado:** 200 — registros: [...]  
**Resultado obtido:** 200 — registros: [...]  
**Status: ✅ Aprovado**

<img width="1093" height="724" alt="image" src="https://github.com/user-attachments/assets/8f055e5c-1c47-49b9-b3ab-d12ff8d7dfc2" />

***