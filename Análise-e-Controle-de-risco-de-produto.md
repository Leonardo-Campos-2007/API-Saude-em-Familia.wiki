# Introdução

A análise FMEA (Failure Mode and Effects Analysis) tem como objetivo identificar possíveis modos de falha do sistema Saúde em Família, avaliando seus efeitos, causas e riscos associados. E a análise considera exclusivamente falhas do produto, desconsiderando aspectos de processo, gestão ou operação. Os modos de falha foram levantados com base nas funções críticas do sistema: registro de medicação, controle de acesso, notificação, registro de dose e entrada de dados.

# Tabela FMEA – Sistema Saúde em Família

| Função | Modo de Falha | Efeito | Causa | S (Severidade) | O (Ocorrência) | D (Detecção) | RPN (S×O×D) | Ação de Controle (Testes de produto) |
|--------|--------------|--------|-------|----------------|----------------|--------------|--------------|------|
| Registro de medicação | F1 – Perda de dados | Histórico inconsistente | Falha no banco / API | 10 | 3 | 3 | 90 | Teste de Volume e Persistência: Validar integridade dos dados após quedas simuladas de conexão.|
| Controle de acesso | F2 – Acesso indevido | Vazamento de dados | Falha de autenticação | 10 | 2 | 2 | 40 | Particionamento de Equivalência: Testar acessos com diferentes perfis (Admin, Médico, Paciente, Visitante). |
| Notificação | F3 – Atraso de notificação | Medicação fora do horário | Problema em fila/serviço | 9 | 4 | 4 | 144 |Tabela de Decisão: Validar disparo de alertas considerando diferentes fusos horários e estados da fila. |
| Registro de dose | F4 – Duplicidade | Superdosagem | Concorrência de usuários | 10 | 3 | 5 | 150 | Teste de Concorrência: Simular múltiplos registros simultâneos para o mesmo paciente/horário.|
| Entrada de dados | F5 – Entrada inválida | Dose incorreta | Falta de validação | 9 | 5 | 3 | 135 | BVA2 e EP: Testar limites (0.1mg, 500mg) e partições de valores (negativos, letras, símbolos). |

---

## Escala utilizada
- **Severidade (S):** 1 (baixo impacto) → 10 (crítico)
- **Ocorrência (O):** 1 (raro) → 10 (frequente)
- **Detecção (D):** 1 (fácil detectar) → 10 (difícil detectar)
- **RPN:** S × O × D

---

# Matriz FMEA (Severidade × Ocorrência)

Representação dos riscos:

| Severidade \ Ocorrência | 1-2 (Baixa) | 3-4 (Média) | 5+ (Alta) |
|------------------------|------------|------------|-----------|
| **9-10 (Crítica)** | F2 | F1, F3, F4 | F5 |
| **7-8 (Alta)** | - | - | - |
| **1-6 (Baixa)** | - | - | - |

---

## Interpretação
- **F4 (Duplicidade)** → Maior risco (RPN 150) 🔴  
- **F3 (Atraso)** e **F5 (Entrada inválida)** → Alto risco 🟠  
- **F1 (Perda de dados)** → Médio-alto 🟡  
- **F2 (Segurança)** → Controlado, mas crítico ⚠️  

---

## Prioridades de ação
1. Implementar controle de concorrência (F4)
2. Garantir precisão de notificações (F3)
3. Reforçar validação de dados (F5)
4. Melhorar resiliência de persistência (F1)
5. Manter segurança robusta (F2)