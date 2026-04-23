#  Layssa

---

#  Partição de Equivalência

##  CT-PE-03
* **ID do Teste:** CT-PE-03  
* **Tipo:** Controle de Falha  
* **Técnica:** Partição de Equivalência  

### Descrição
Validar a recuperação de dados do sistema a partir de diferentes cenários de backup.

### Pré-condição
Sistema com backups previamente realizados.

### Entrada
- Backup válido  
- Backup corrompido  
- Ausência de backup  

### Passos
1. Simular falha no sistema  
2. Executar restauração com backup válido  
3. Executar restauração com backup corrompido  
4. Tentar restauração sem backup  

### Resultado Esperado
- Backup válido → dados restaurados corretamente  
- Backup corrompido → erro controlado exibido  
- Sem backup → sistema informa indisponibilidade  

- **Modo de Falha Relacionado:** F11  

---

#  Análise de Valor de Borda

##  CT-BV-03
* **ID do Teste:** CT-BV-03  
* **Tipo:** Controle de Falha  
* **Técnica:** Valor de Borda  

### Descrição
Validar o comportamento da sessão do usuário em limites de tempo de expiração.

### Pré-condição
Usuário autenticado no sistema.

### Entrada
- Tempo mínimo de sessão  
- Tempo máximo de sessão permitido  

### Passos
1. Configurar sessão com tempo mínimo  
2. Verificar expiração imediata  
3. Configurar sessão com tempo máximo  
4. Manter usuário ativo até o limite  

### Resultado Esperado
- Sessão mínima → expira corretamente  
- Sessão máxima → permanece ativa até o limite definido  

- **Modo de Falha Relacionado:** F12  

---

##  CT-BV-04
* **ID do Teste:** CT-BV-04  
* **Tipo:** Controle de Falha  
* **Técnica:** Valor de Borda  

### Descrição
Validar a geração de relatórios com volumes extremos de dados.

### Pré-condição
Base de dados populada com registros.

### Entrada
- Quantidade mínima de dados (1 registro)  
- Quantidade máxima de dados (grande volume)  

### Passos
1. Gerar relatório com poucos dados  
2. Gerar relatório com grande volume de dados  

### Resultado Esperado
- Relatório com poucos dados → exibido corretamente  
- Relatório com grande volume → processado sem erro ou perda de dados  

- **Modo de Falha Relacionado:** F13  

---

#  Tabela de Decisão

##  CT-TD-03
* **ID do Teste:** CT-TD-03  
* **Tipo:** Controle de Falha  
* **Técnica:** Tabela de Decisão  

### Descrição
Validar o envio de notificações para cuidadores em diferentes condições de rede.

### Pré-condição
Sistema configurado com envio de notificações.

### Entrada

| Condição de Rede | Envio de Notificação | Resultado Esperado |
|------------------|--------------------|-------------------|
| Ativa            | Enviar alerta      | Entregue com sucesso |
| Instável         | Enviar alerta      | Tentativa de reenvio |
| Inativa          | Enviar alerta      | Falha registrada |

### Passos
1. Simular cada condição de rede  
2. Enviar notificações  
3. Verificar comportamento do sistema  

### Resultado Esperado
O sistema deve entregar, reenviar ou registrar falhas conforme a condição da rede.

- **Modo de Falha Relacionado:** F14  

---

##  CT-TD-04
* **ID do Teste:** CT-TD-04  
* **Tipo:** Controle de Falha  
* **Técnica:** Tabela de Decisão  

### Descrição
Validar o comportamento do sistema em diferentes fusos horários.

### Pré-condição
Sistema com agendamento de medicamentos configurado.

### Entrada

| Fuso Horário | Horário de Verão | Resultado Esperado |
|-------------|------------------|-------------------|
| UTC-3       | Não              | Alerta correto |
| UTC-3       | Sim              | Ajuste automático |
| UTC-5       | Não              | Conversão correta |

### Passos
1. Configurar diferentes fusos horários  
2. Simular horários de medicação  
3. Verificar disparo dos alertas  

### Resultado Esperado
Os alertas devem respeitar corretamente o fuso horário e ajustes de horário de verão.

- **Modo de Falha Relacionado:** F15  