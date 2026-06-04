***
# Url Usada:
<img width="1095" height="980" alt="image" src="https://github.com/user-attachments/assets/e07be7b6-4721-4cbb-9e14-7116bfd7f506" />

# Scripts de Teste: https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/tree/main/scriptsTestes-Gustavo
***

# Casos de Testes:

## CT01 — mes ausente ou inválido
## URL: GET http://localhost:3000/agenda/1?mes=2026-0
<img width="1085" height="740" alt="image" src="https://github.com/user-attachments/assets/6f0e9be5-cefb-4ed6-8b5a-1d68a565e1b1" />

## CT02 — Usuário sem medicamentos
## URL: GET http://localhost:3000/agenda/999?mes=2025-06
<img width="1097" height="756" alt="image" src="https://github.com/user-attachments/assets/cb24d9bb-0472-4e0c-b9f7-77c9cfc0f2e8" />

## CT03 — Medicamentos sem atividade no mês
## URL: GET http://localhost:3000/agenda/1?mes=2020-01
<img width="1094" height="727" alt="image" src="https://github.com/user-attachments/assets/ec342757-8e3f-439f-ae84-4487812a85ad" />

## CT04 — Medicamentos ativos no mês
## URL: GET http://localhost:3000/agenda/1?mes=2025-06
<img width="1093" height="724" alt="image" src="https://github.com/user-attachments/assets/8f055e5c-1c47-49b9-b3ab-d12ff8d7dfc2" />



