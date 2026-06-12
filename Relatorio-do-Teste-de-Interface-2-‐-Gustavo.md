---

# Relatório de Execução de Testes — Cards de Estatísticas

## Report.Html:
<img width="1920" height="967" alt="image" src="https://github.com/user-attachments/assets/cabb03e9-7620-4bb7-b239-aa810ca203ba" />

---

### CT03 — Doses programadas hoje, sem registros no mês
**Resultado esperado:** stat-hoje > 0, stat-tomadas = 0, stat-perdidas = 0  
**Resultado obtido:** stat-hoje = 0 (usuário sem doses programadas para hoje no banco)  
**Status: ❌ Reprovado**

**Evidência da falha:** `'0 > 0' should be true.`  
O usuário de teste não possui doses programadas para o dia atual, impossibilitando a validação deste cenário com os dados disponíveis no banco.

---

### CT04 — Doses programadas e registradas no mês
**Resultado esperado:** stat-tomadas > 0, adesão exibe percentual  
**Resultado obtido:** stat-tomadas = 0  
**Status: ❌ Reprovado**

**Evidência da falha:** `'0 > 0' should be true.`  
O usuário de teste não possui administrações registradas no mês atual.

---

### CT05 — Todas as doses do mês foram tomadas
**Resultado esperado:** stat-perdidas = 0, stat-adesao = 100%  
**Resultado obtido:** stat-adesao = —  
**Status: ❌ Reprovado**

**Evidência da falha:** `The text of element 'id=stat-adesao' should have been '100%' but it was '—'.`  
Sem administrações registradas no mês, a taxa de adesão não é calculada.

---