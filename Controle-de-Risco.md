
# Ações de Controle Baseadas em Teste

Leonardo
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

---

**Layssa S. Xavier R. Santos**  
## AC11 – Teste de Recuperação de Backup
- **Descrição sucinta do teste:**  
  Simular falhas no sistema (queda de energia, erro de servidor) e executar a restauração do backup para verificar se todos os dados do paciente são recuperados de forma íntegra e completa.
- **Modo de falha controlado:**  
  F11 – Backup não executado corretamente.

---

## AC12 – Teste de Expiração e Renovação de Sessão
- **Descrição sucinta do teste:**  
  Simular diferentes tempos de uso do sistema, incluindo inatividade prolongada, para validar se a sessão expira corretamente e se o token é renovado sem impedir o acesso do usuário.
- **Modo de falha controlado:**  
  F12 – Sessão expira incorretamente.

---

## AC13 – Teste de Validação de Relatórios
- **Descrição sucinta do teste:**  
  Gerar relatórios com diferentes volumes e combinações de dados e comparar os resultados com cálculos esperados para garantir consistência e precisão das informações.
- **Modo de falha controlado:**  
  F13 – Geração de relatório incorreta.

---

## AC14 – Teste de Envio de Notificações para Cuidadores
- **Descrição sucinta do teste:**  
  Simular o envio de alertas em diferentes cenários (falha de rede, atraso, múltiplos envios) e validar se o sistema realiza reenvios automáticos e confirma a entrega ao cuidador.
- **Modo de falha controlado:**  
  F14 – Falha no envio de alertas para cuidadores.

---

## AC15 – Teste de Consistência de Fuso Horário
- **Descrição sucinta do teste:**  
  Configurar o sistema em diferentes fusos horários e simular mudanças de horário de verão para verificar se os alertas de medicação são disparados nos horários corretos.
- **Modo de falha controlado:**  
  F15 – Erro ao considerar fuso horário/horário de verão.