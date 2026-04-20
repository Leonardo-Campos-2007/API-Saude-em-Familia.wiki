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
| Notificação | F6 - O alarme dispara no horário correspondente a outro medicamento. | Dose Incorreta | 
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


Função | Modo de Falha | Efeito | Causa | S (Severidade) | O (Ocorrência) | D (Detecção) | RPN (S×O×D) | Ação de Controle (Testes de produto)
-- | -- | -- | -- | -- | -- | -- | -- | --
Registro de medicação | F1 – Perda de dados | Histórico inconsistente | Falha no banco / API | 10 | 3 | 3 | 90 | Teste de Volume e Persistência: Validar integridade dos dados após quedas simuladas de conexão.
Controle de acesso | F2 – Acesso indevido | Vazamento de dados | Falha de autenticação | 10 | 2 | 2 | 40 | Particionamento de Equivalência: Testar acessos com diferentes perfis (Admin, Médico, Paciente, Visitante).
Notificação | F3 – Atraso de notificação | Medicação fora do horário | Problema em fila/serviço | 9 | 4 | 4 | 144 | Tabela de Decisão: Validar disparo de alertas considerando diferentes fusos horários e estados da fila.
Registro de dose | F4 – Duplicidade | Superdosagem | Concorrência de usuários | 10 | 3 | 5 | 150 | Teste de Concorrência: Simular múltiplos registros simultâneos para o mesmo paciente/horário.
Entrada de dados | F5 – Entrada inválida | Dose incorreta | Falta de validação | 9 | 5 | 3 | 135 | BVA e EP: Testar limites (0.1mg, 500mg) e partições de valores (negativos, letras, símbolos).
Notificação | F6 – O alarme dispara no horário correspondente a outro medicamento. | Dose incorreta (risco de ingestão do remédio errado) | Erro de indexação no banco de dados local ou falha no scheduler. | 10 | 3 | 6 | 180 | Teste de Transição de Estado e Casos de Uso: Criar cronogramas densos e validar se o ID do alerta bate com o ID do remédio no disparo.
Interface de Usuário | F7 – Baixo contraste de cores e fonte pequena. | Omissão ou troca de medicação por dificuldade de leitura. | UI não segue as diretrizes de acessibilidade (WCAG) para idosos. | 8 | 7 | 2 | 112 | Testes de Usabilidade e Acessibilidade: Uso de ferramentas de análise de contraste e testes com usuários reais da terceira idade.
Cadastro de Receita | F8 – Ausência de alerta sobre interações medicamentosas perigosas. | Intoxicação ou anulação do efeito dos remédios. | Banco de dados farmacológico desatualizado ou falha na API. | 10 | 4 | 8 | 320 | Teste de Integração e Tabela de Decisão: Validar o cruzamento de remédios incompatíveis, forçando o sistema a emitir alertas críticos.
Sincronização | F9 – Perda de dados offline (confirmação não sobe para a nuvem). | Falso alerta para o cuidador, gerando pânico ou dupla dosagem. | Ausência de cache local adequado ou falha na rotina de reconexão. | 8 | 6 | 4 | 192 | Teste de Interrupção de Rede (Chaos Engineering): Alternar entre Wi-Fi, 4G e Modo Avião durante a confirmação e verificar o handshake.
Execução do Sistema | F10 – Incompatibilidade com versões antigas do Android/iOS. | Aplicativo fecha sozinho (crash) ou não instala. | Uso de bibliotecas recentes incompatíveis com celulares antigos. | 6 | 8 | 2 | 96 | Teste de Compatibilidade e Fragmentação: Rodar automações em Device Farms, focando em sistemas operacionais com 4 a 6 anos de defasagem.

