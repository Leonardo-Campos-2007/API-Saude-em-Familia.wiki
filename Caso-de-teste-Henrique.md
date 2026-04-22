# Henrique Filizola Salmito Ramos 

# Casos de Teste 

## 📌 Partição de Equivalência (Foco: Cadastro de Remédio)

---

### CT-MED-01

**ID do Teste:** CT-MED-01  
**Tipo:** Aceite  
**Técnica:** Partição de Equivalência  

**Descrição:** Validar cadastro de intervalo de horas válido (ex: a cada 8h)  
**Entrada:** Valor "8" no campo de intervalo  

**Resultado Esperado:**  
Agendamento salvo com sucesso e notificações programadas corretamente  

---

### CT-MED-02

**ID do Teste:** CT-MED-02  
**Tipo:** Controle de Falha  
**Técnica:** Partição de Equivalência  

**Descrição:** Validar rejeição de frequência impossível (ex: 0 vezes ao dia)  
**Entrada:** Valor "0" no campo de frequência diária  

**Resultado Esperado:**  
Sistema deve impedir a gravação e exibir alerta de "Frequência Inválida"  

---

## 📌 Análise de Valor de Borda (Foco: Dosagem e Horário)

---

### CT-MED-03

**ID do Teste:** CT-MED-03  
**Tipo:** Aceite  
**Técnica:** Valor de Borda  

**Descrição:** Validar o disparo da notificação no horário exato configurado  
**Entrada:** Horário atual igual ao horário agendado (ex: 08:00:00)  

**Resultado Esperado:**  
A notificação de "Hora do Remédio" deve aparecer imediatamente no dispositivo do paciente  

---

### CT-MED-04

**ID do Teste:** CT-MED-04  
**Tipo:** Controle de Falha  
**Técnica:** Valor de Borda  

**Descrição:** Validar limite mínimo de caracteres no nome do medicamento  
**Entrada:** Campo de nome com apenas 1 caractere ou vazio  

**Resultado Esperado:**  
Sistema deve bloquear o cadastro e solicitar um nome válido (mínimo de 3 caracteres)  

---

## 📌 Tabela de Decisão (Foco: Alerta Familiar)

Esta técnica valida a regra de negócio onde o familiar é notificado caso o paciente não tome o medicamento no tempo adequado.

---

### CT-MED-05

| Paciente tomou o remédio? | Tempo de atraso > 15 min? | Familiar está monitorando? | Resultado Esperado                         |
|---------------------------|---------------------------|-----------------------------|--------------------------------------------|
| Sim                       | Não                       | Sim                         | Não envia alerta ao familiar               |
| Não                       | Sim                       | Sim                         | Envia alerta de urgência ao familiar       |
| Não                       | Não                       | Sim                         | Aguarda o tempo limite                     |
| Não                       | Sim                       | Não                         | Registra falha no sistema                  |

**ID do Teste:** CT-MED-05  
**Tipo:** Aceite / Controle de Falha  
**Técnica:** Tabela de Decisão  

**Descrição:**  
Validar a lógica de notificação para familiares com base no comportamento do paciente e no tempo de atraso  

**Resultado Esperado:**  
Sistema deve executar corretamente as ações conforme cada cenário definido na tabela  