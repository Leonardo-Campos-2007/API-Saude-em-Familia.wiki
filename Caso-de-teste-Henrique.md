# Henrique Filizola Salmito Ramos 

## Partição de Equivalência

---

### CT-PE-03

**ID do Teste:** CT-PE-03  
**Tipo:** Controle de Falha  
**Técnica:** Partição de Equivalência  

**Descrição**  
Validar o comportamento do sistema ao cadastrar horários duplicados para o mesmo medicamento.  

**Pré-condição**  
Usuário autenticado e com funcionalidade de cadastro disponível.  

**Entrada**  
Horário 1: 10:00  
Horário 2: 10:00 (duplicado)  

**Passos**  
Cadastrar um medicamento com horário 10:00  
Tentar cadastrar o mesmo medicamento novamente no mesmo horário  
Confirmar o cadastro  

**Resultado Esperado**  
O sistema deve impedir o cadastro duplicado ou alertar o usuário sobre conflito de horário.  

**Modo de Falha Relacionado:** F2  

---

### CT-PE-04

**ID do Teste:** CT-PE-04  
**Tipo:** Controle de Falha  
**Técnica:** Partição de Equivalência  

**Descrição**  
Validar o cadastro de medicamento com diferentes tipos de dosagem.  

**Pré-condição**  
Sistema disponível com campos de dosagem habilitados.  

**Entrada**  
Dosagem válida: 500mg  
Dosagem inválida: "abc"  

**Passos**  
Cadastrar medicamento com dosagem válida  
Cadastrar medicamento com dosagem inválida  
Comparar comportamento do sistema  

**Resultado Esperado**  
Dosagem válida → aceita  
Dosagem inválida → rejeitada com mensagem de erro  

**Modo de Falha Relacionado:** F3  

---

## Análise de Valor de Borda

---

### CT-BV-03

**ID do Teste:** CT-BV-03  
**Tipo:** Controle de Falha  
**Técnica:** Valor de Borda  

**Descrição**  
Validar o limite máximo de horários cadastrados para um mesmo medicamento.  

**Pré-condição**  
Usuário autenticado no sistema.  

**Entrada**  
Quantidade máxima permitida de horários  
Quantidade acima do limite permitido  

**Passos**  
Cadastrar medicamento com número máximo de horários  
Tentar adicionar um horário extra  
Salvar configuração  

**Resultado Esperado**  
Sistema deve aceitar até o limite e bloquear valores excedentes  

**Modo de Falha Relacionado:** F4  

---

### CT-BV-04

**ID do Teste:** CT-BV-04  
**Tipo:** Controle de Falha  
**Técnica:** Valor de Borda  

**Descrição**  
Validar comportamento do sistema no limite mínimo de intervalo entre notificações.  

**Pré-condição**  
Sistema com agendamento ativo.  

**Entrada**  
Intervalo mínimo permitido: 1 minuto  
Intervalo inválido: 0 minuto  

**Passos**  
Configurar intervalo mínimo permitido  
Configurar intervalo inválido  
Verificar resposta do sistema  

**Resultado Esperado**  
Intervalo válido → aceito  
Intervalo inválido → rejeitado com mensagem de erro  

**Modo de Falha Relacionado:** F1  

---

## Tabela de Decisão

---

### CT-TD-03

**ID do Teste:** CT-TD-03  
**Tipo:** Controle de Falha  
**Técnica:** Tabela de Decisão  

**Descrição**  
Validar o envio de notificações conforme o status do usuário e configurações do sistema.  

**Pré-condição**  
Usuário com notificações configuráveis e medicamento agendado.  

**Entrada**

| Usuário ativo | Notificação habilitada | Resultado esperado |
|--------------|------------------------|-------------------|
| Sim          | Sim                    | Notifica          |
| Sim          | Não                    | Não notifica      |
| Não          | Sim                    | Notifica          |
| Não          | Não                    | Não notifica      |

**Passos**  
Configurar cada cenário da tabela  
Aguardar o horário da notificação  
Verificar comportamento do sistema  

**Resultado Esperado**  
Sistema deve respeitar as configurações de notificação em todos os cenários  

**Modo de Falha Relacionado:** F5  

---

### CT-TD-04

**ID do Teste:** CT-TD-04  
**Tipo:** Controle de Falha  
**Técnica:** Tabela de Decisão  

**Descrição**  
Validar o registro de confirmação do uso do medicamento pelo usuário.  

**Pré-condição**  
Medicamento previamente agendado no sistema.  

**Entrada**

| Usuário confirmou | Tempo dentro do prazo | Resultado esperado |
|------------------|----------------------|-------------------|
| Sim              | Sim                  | Registra sucesso  |
| Sim              | Não                  | Registra atraso   |
| Não              | Sim                  | Aguarda ação      |
| Não              | Não                  | Marca como perdido|

**Passos**  
Executar cada cenário da tabela  
Simular ação do usuário  
Verificar registros no sistema  

**Resultado Esperado**  
Sistema deve registrar corretamente o status conforme cada condição  

**Modo de Falha Relacionado:** F6  