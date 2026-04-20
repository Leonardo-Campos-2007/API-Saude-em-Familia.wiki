
# Ações de Controle Baseadas em Teste

## AC1 – Validação de Persistência
- **Descrição sucinta do teste:**  
Cadastrar uma medicação e verificar se o registro permanece salvo mesmo após atualização da página ou reinício da sessão.
- **Modo de falha controlado:**  
F1 – Perda de dados

---

## AC2 – Teste de Autenticação e Permissão
- **Descrição sucinta do teste:**  
Tentar acessar dados do paciente sem login ou com permissões insuficientes, garantindo que o acesso seja bloqueado.
- **Modo de falha controlado:**  
F2 – Acesso indevido

---

## AC3 – Teste de Envio de Lembrete
- **Descrição sucinta do teste:**  
Verificar se a notificação é enviada no horário programado com tolerância de ± 5 segundos.
- **Modo de falha controlado:**  
F3 – Atraso de notificação

---

## AC4 – Teste de Duplicidade de Registro
- **Descrição sucinta do teste:**  
Simular dois cuidadores registrando a mesma medicação simultaneamente e validar que o sistema evita duplicação.
- **Modo de falha controlado:**  
F4 – Duplicidade de registro

---

## AC5 – Teste de Validação de Entrada
- **Descrição sucinta do teste:**  
Inserir valores inválidos (ex: dosagem negativa ou texto) e verificar se o sistema impede o cadastro.
- **Modo de falha controlado:**  
F5 – Entrada inválida

# Ações de Controle Baseadas em Teste

## AC6 – Teste de Paridade de Notificação
- **Descrição sucinta do teste:**  
Agendar múltiplos medicamentos em horários próximos e validar se o nome exibido na notificação corresponde exatamente ao ID do medicamento disparado pelo sistema.
- **Modo de falha controlado:**  
F6 – Alarme dispara para o medicamento errado.

---

## AC7 – Verificação de Conformidade Visual (Acessibilidade)
- **Descrição sucinta do teste:**  
Aplicar ferramentas de análise de contraste (WCAG) e simular o uso do aplicativo com a fonte do sistema em tamanho máximo para garantir legibilidade e ausência de quebra de layout.
- **Modo de falha controlado:**  
F7 – Interface inacessível (fonte pequena/baixo contraste).

---

## AC8 – Teste de Regra de Negócio (Interações)
- **Descrição sucinta do teste:**  
Tentar cadastrar uma combinação de fármacos pré-definida como perigosa e verificar se o sistema bloqueia a ação ou emite um alerta de prioridade máxima.
- **Modo de falha controlado:**  
F8 – Ausência de alerta sobre interações medicamentosas.

---

## AC9 – Teste de Sincronização em Rede Instável
- **Descrição sucinta do teste:**  
Simular o registro de uma dose em modo offline e, após reestabelecer a conexão, verificar se o dado foi transmitido corretamente para o banco de dados e para o cuidador.
- **Modo de falha controlado:**  
F9 – Perda de dados offline (falha de sincronização).

---

## AC10 – Teste de Compatibilidade Retroativa (Legacy)
- **Descrição sucinta do teste:**  
Instalar e executar as funções críticas do aplicativo em dispositivos físicos (ou emuladores) com versões de sistema operacional de gerações anteriores (ex: Android 8 ou iOS 12).
- **Modo de falha controlado:**  
F10 – Incompatibilidade com versões antigas.