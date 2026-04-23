#  Júlia:

#  Partição de Equivalência

##  CT-PE-31
* **ID do Teste:** CT-PE-31  
* **Tipo:** Controle de Falha  
* **Técnica:** Partição de Equivalência  

### Descrição
Validar que o sistema não registra confirmação de dose sem interação real do usuário.

### Pré-condição
Usuário autenticado com medicamento programado para o horário atual.

### Entrada
- Clique intencional no botão "Tomado"
- Toque acidental sobreposto a outro elemento 
- Comando de leitor de tela (acessibilidade) simulando confirmação
- Evento fantasma gerado por falha de driver touch

### Passos
1.Posicionar tela de confirmação
2. Simular cada tipo de entrada
3. Verificar registro no histórico

### Resultado Esperado
- Clique intencional → registro confirmado
- Demais entradas → nenhum registro indevido no histórico  

- **Modo de Falha Relacionado:** F31  

---

#  Análise de Valor de Borda

##  CT-BV-32
* **ID do Teste:** CT-BV-32  
* **Tipo:** Controle de Falha  
* **Técnica:**Partição de Equivalência

### Descrição
Validar que o sistema impede o registro de uma mesma dose mais de uma vez para o mesmo horário.

### Pré-condição
Medicamento programado para horário específico; primeira dose já registrada como "tomada".

### Entrada
- Segundo registro no mesmo horário e janela de tolerância 
- Segundo registro fora da janela de tolerância
- Segundo registro com usuário diferente (cuidador + paciente)
- Segundo registro após reinício do aplicativo 

### Passos
1. Registrar primeira dose  
2. Aguardar confirmação no sistema
3. Tentar segundo registro em cada cenário
4.Verificar resposta do sistema e histórico  

### Resultado Esperado
-Todos os segundos registros são rejeitados com mensagem clara

- **Modo de Falha Relacionado:** F32  

---

##  CT-BV-31
* **ID do Teste:** CT-BV-31  
* **Tipo:** Controle de Falha  
* **Técnica:** Valor de Borda  

### Descrição
Validar a geração de relatórios com volumes extremos de dados.

### Pré-condição
Sistema com histórico de medicações populado para um paciente.

### Entrada
- Mínimo: 1 medicamento por semana, 1 dose  
- Médio: 5 medicamentos por dia, 7 dias
- Máximo: 15 medicamentos por dia, 7 dias (volume extremo)  

### Passos
1. Solicitar exportação do relatório semanal em PDF/CSV  
2. Abrir arquivo gerados
3.Verificar se todos os registros estão presentes
4.Verificar se horários, doses e nomes estão legíveis
  

### Resultado Esperado
- Arquivo gerado sem timeout  
- Nenhuma linha ou dado truncado
- Formatação preservada em todos os limites  

- **Modo de Falha Relacionado:** F33  

##  CT-BV-32
* **ID do Teste:** CT-BV-32  
* **Tipo:** Controle de Falha  
* **Técnica:** Valor de Borda  

### Descrição
Validar o alerta de medicamento vencido nos limites da data de validade.

### Pré-condição
Medicamento cadastrado com data de validade definida.

### Entrada
- Data de validade = hoje
- Data de validade = ontem (1 dia vencido)
- Máximo: 15 medicamentos por dia, 7 dias (volume extremo)
- Data de validade há 30 dias  

### Passos
1. Tentar registrar dose do medicamento 
2. Observar alertas exibidos
3.Verificar se registro é permitido ou bloqueado
4.Verificar histórico de tentativas
  

### Resultado Esperado
- Validade amanhã → permite sem alerta ou com alerta brando 
- Validade hoje → alerta visível, mas permite
-Validade ontem e 30 dias → alerta crítico bloqueante ou com confirmação forçada 

- **Modo de Falha Relacionado:** F34 
---

#  Tabela de Decisão

##  CT-TD-03
* **ID do Teste:** CT-TD-31  
* **Tipo:** Controle de Falha  
* **Técnica:** Tabela de Decisão  

### Descrição
Validar o comportamento do sistema diante de diferentes níveis de bateria antes de alarmes programados.

### Pré-condição
Dispositivo com capacidade de simular nível de bateria; alarmes programados para os próximos 60 minutos.

### Entrada

|Nível de Bateria	|Alerta prévio do sistema	|Alarmes disparam	|Registro em log

|----------------------------|---------------------------------------|-----------------------------|

|Acima de 20%	        |Não	                        |Sim			 |Normal

|Entre 10% e 20%        |Sim (notificação única)        |Sim                     |Advertência

|Entre 5% e 9%	        |Sim (alarme repetido)	        |Sim (prioritário)	 |Crítico

|Abaixo de 5%	Sim     |(último aviso)		        |Sim, mas pode falhar
                                                         se descarga antes       |Crítico

|0% (desligamento)      |Não possível (fora do ar)      |Não		         |Falha registrada     									 pós-reboot

### Passos
1. Simular cada nível de bateria  
2. Aguardar horário de alarme programado
3. Verificar emissão de alerta prévio (se aplicável)
4. Verificar se alarmes de medicação dispararam
5.Após recarga, verificar logs de eventos perdidos  

### Resultado Esperado
- Bateria ≥ 5% → todos os alarmes disparam
- Bateria < 5% com desligamento → sistema, após reinício, informa alarmes perdidos e sugere verificação manual
- Alerta prévio deve ser claramente distinto do alarme de medicação
- **Modo de Falha Relacionado:** F15  
