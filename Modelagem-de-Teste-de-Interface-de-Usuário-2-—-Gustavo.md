---

# Modelagem de Teste de Interface de Usuário — Cards de Estatísticas

---

## Condições:

| # | Condição |
|---|----------|
| C1 | Usuário possui medicamentos cadastrados |
| C2 | Existem doses programadas para hoje |
| C3 | Existem doses registradas no mês |
| C4 | Todas as doses do mês foram tomadas |

---

## Tabela de Decisão:

| | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| **C1** Medicamentos cadastrados | ✗ | ✓ | ✓ | ✓ | ✓ |
| **C2** Doses programadas hoje | — | ✗ | ✓ | ✓ | ✓ |
| **C3** Doses registradas no mês | — | — | ✗ | ✓ | ✓ |
| **C4** Todas as doses tomadas | — | — | — | ✗ | ✓ |
| **Ação** stat-hoje | 0 | 0 | > 0 | > 0 | > 0 |
| **Ação** stat-tomadas | 0 | 0 | 0 | > 0 | > 0 |
| **Ação** stat-perdidas | 0 | 0 | 0 | > 0 | 0 |
| **Ação** stat-adesao | — | — | — | < 100% | 100% |

## Casos de Teste:

### CT01 — Usuário sem medicamentos cadastrados
- **Ação:** Acessar o calendário com usuário sem medicamentos
- **Esperado:**
  - stat-hoje = 0
  - stat-tomadas = 0
  - stat-perdidas = 0
  - stat-adesao = —

---

### CT02 — Usuário com medicamentos, sem doses hoje
- **Ação:** Acessar o calendário com medicamentos cadastrados fora do dia atual
- **Esperado:**
  - stat-hoje = 0
  - stat-tomadas = 0
  - stat-perdidas = 0
  - stat-adesao = —

---

### CT03 — Doses programadas hoje, sem registros no mês
- **Ação:** Acessar o calendário com medicamentos ativos hoje mas sem administrações registradas
- **Esperado:**
  - stat-hoje > 0
  - stat-tomadas = 0
  - stat-perdidas = 0
  - stat-adesao = —

---

### CT04 — Doses programadas e registradas no mês
- **Ação:** Acessar o calendário com medicamentos ativos e administrações registradas
- **Esperado:**
  - stat-hoje > 0
  - stat-tomadas > 0
  - stat-perdidas >= 0
  - stat-adesao exibe percentual (ex: 80%)

---

### CT05 — Todas as doses do mês foram tomadas
- **Ação:** Acessar o calendário com todas as administrações do mês registradas como tomadas
- **Esperado:**
  - stat-hoje > 0
  - stat-tomadas > 0
  - stat-perdidas = 0
  - stat-adesao = 100%
---