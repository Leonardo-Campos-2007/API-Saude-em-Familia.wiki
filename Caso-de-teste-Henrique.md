# Henrique Filizola Salmito Ramos 
# Casos de Teste

## Partição de Equivalência

---

### CT-PE-03

**ID do Teste:** CT-PE-03  
**Tipo:** Controle de Falha  
**Técnica:** Partição de Equivalência  

**Descrição**  
Validar o comportamento do sistema ao cadastrar horários duplicados para o mesmo medicamento.  

**Pré-condição**  
Usuário possui medicamento cadastrado.  

**Entrada**  
Horário 1 → 10:00  
Horário 2 → 10:00 (duplicado)  

**Passos**  
Cadastrar um medicamento com horário 10:00  
Tentar cadastrar o mesmo medicamento novamente no mesmo horário  
Confirmar operação  

**Resultado Esperado**  
O sistema deve impedir duplicidade ou alertar o usuário sobre conflito de horário.  

**Modo de Falha Relacionado:** F2  

---

### CT-PE-04

**ID do Teste:** CT-PE-04  
**Tipo:** Controle de Falha  
**Técnica:** Partição de Equivalência  

**Descrição**  
Validar cadastro de medicamento com diferentes categorias de dosagem.  

**Pré-condição**  
Sistema com tipos de dosagem definidos.  

**Entrada**  
Dosagem válida (ex: 500mg)  
Dosagem inválida (ex: texto livre "abc")  

**Passos**  
Cadastrar medicamento com dosagem válida  
Cadastrar medicamento com dosagem inválida  
Comparar comportamento  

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
Validar limite máximo de horários cadastrados para um mesmo medicamento.  

**Pré-condição**  
Usuário autenticado no sistema.  

**Entrada**  
Número máximo permitido de horários  
Número acima do limite permitido  

**Passos**  
Cadastrar medicamento com quantidade máxima de horários  
Tentar adicionar um horário extra  
Salvar configuração  

**Resultado Esperado**  
Sistema deve permitir até o limite e bloquear valores excedentes  

**Modo de Falha Relacionado:** F4  

---

### CT-BV-04

**ID do Teste:** CT-BV-04  
**Tipo:** Controle de Falha  
**Técnica:** Valor de Borda  

**Descrição**  
Validar comportamento do sistema no limite de tempo entre notificações.  

**Pré-condição**  
Sistema com agendamento ativo.  

**Entrada**  
Intervalo mínimo permitido (ex: 1 minuto)  
Intervalo abaixo do mínimo (ex: 0 minuto)  

**Passos**  
Configurar intervalo mínimo permitido  
Configurar intervalo abaixo do mínimo  
Observar comportamento  

**Resultado Esperado**  
Intervalo válido → aceito  
Intervalo inválido → rejeitado com aviso  

**Modo de Falha Relacionado:** F1  

---

## Tabela de Decisão

---

### CT-TD-03

**ID do Teste:** CT-TD-03  
**Tipo:** Controle de Falha  
**Técnica:** Tabela de Decisão  

**Descrição**  
Validar comportamento do sistema no envio de notificações baseado no status do usuário.  

**Pré-condição**  
Usuário com medicamento agendado.  

**Entrada**

| Usuário ativo | Notificação habilitada | Resultado esperado |
|--------------|------------------------|-------------------|
| Sim          | Sim                    | Notifica          |
| Sim          | Não                    | Não notifica      |
| Não          | Sim                    | Notifica          |
| Não          | Não                    | Não notifica      |

**Passos**  
Configurar cada cenário da tabela  
Aguardar horário de notificação  
Validar comportamento  

**Resultado Esperado**  
Sistema deve respeitar as configurações de notificação em cada cenário  

**Modo de Falha Relacionado:** F5  

---

### CT-TD-04

**ID do Teste:** CT-TD-04  
**Tipo:** Controle de Falha  
**Técnica:** Tabela de Decisão  

**Descrição**  
Validar comportamento do sistema ao registrar confirmação de uso do medicamento.  

**Pré-condição**  
Medicamento agendado para o usuário.  

**Entrada**

| Usuário confirmou | Tempo dentro do prazo | Resultado esperado |
|------------------|----------------------|-------------------|
| Sim              | Sim                  | Registra sucesso  |
| Sim              | Não                  | Registra atraso   |
| Não              | Sim                  | Aguarda ação      |
| Não              | Não                  | Marca como perdido|

**Passos**  
Executar cada cenário  
Registrar ou não a ação do usuário  
Verificar registros  

**Resultado Esperado**  
Sistema deve registrar corretamente o estado conforme cada condição  

**Modo de Falha Relacionado:** F6  