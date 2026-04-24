LEONARDO GOMES CAMPOS

<img width="1593" height="394" alt="{679EEA29-5BA5-4439-B3F3-9631DB3A03BD}" src="https://github.com/user-attachments/assets/3f3afd79-4b9d-42ff-8958-5b89216e3df9" />


# Testes de Aceite e Controle de Falhas

## Testes de Aceite

## T1 – Cadastro de Paciente com Sucesso
- **Requisito relacionado:** RF1  
- **Descrição do teste:**  
Validar que o sistema permite cadastrar um paciente ao preencher todos os dados obrigatórios corretamente.
- **Resultado esperado:**  
O paciente é salvo com sucesso e uma mensagem de confirmação é exibida.

---

## T2 – Associação de Cuidador ao Paciente
- **Requisito relacionado:** RF2  
- **Descrição do teste:**  
Verificar se é possível cadastrar um cuidador e associá-lo a um paciente existente.
- **Resultado esperado:**  
O cuidador é vinculado ao paciente e passa a ter acesso às informações.

---

## T3 – Cadastro de Medicamento com Dados Válidos
- **Requisito relacionado:** RF3  
- **Descrição do teste:**  
Cadastrar um medicamento informando dose, frequência e horários válidos.
- **Resultado esperado:**  
O medicamento é salvo corretamente e exibido na lista do paciente.

---

## T4 – Registro de Administração de Medicamento
- **Requisito relacionado:** RF4  
- **Descrição do teste:**  
Registrar a administração de um medicamento dentro da janela de tempo permitida.
- **Resultado esperado:**  
O sistema registra a administração e atualiza o histórico.

---

## T5 – Envio de Lembrete no Horário Programado
- **Requisito relacionado:** RF4  
- **Descrição do teste:**  
Verificar se o sistema envia notificações no horário configurado para o medicamento.
- **Resultado esperado:**  
Os cuidadores recebem o lembrete corretamente no horário definido.

---

## Testes de Controle de Falhas

## TF1 – Falha ao Cadastrar Paciente sem Dados Obrigatórios
- **Modo de falha controlado:** F1 – Dados incompletos  
- **Descrição do teste:**  
Tentar cadastrar um paciente sem preencher campos obrigatórios.
- **Resultado esperado:**  
O sistema impede o cadastro e exibe mensagem de erro.

---

## TF2 – Falha na Associação de Cuidador Inexistente
- **Modo de falha controlado:** F2 – Associação inválida  
- **Descrição do teste:**  
Tentar associar um cuidador que não está cadastrado no sistema.
- **Resultado esperado:**  
O sistema bloqueia a ação e informa erro.

---

## TF3 – Cadastro de Medicamento com Dados Inválidos
- **Modo de falha controlado:** F3 – Dados inconsistentes  
- **Descrição do teste:**  
Cadastrar medicamento sem dose ou horários definidos.
- **Resultado esperado:**  
O sistema não permite salvar e alerta o usuário.

---

## TF4 – Registro Duplicado de Administração
- **Modo de falha controlado:** F4 – Duplicidade de registro  
- **Descrição do teste:**  
Tentar registrar duas administrações para o mesmo horário.
- **Resultado esperado:**  
O sistema impede duplicidade e exibe aviso.

---

## TF5 – Falha no Envio de Notificação
- **Modo de falha controlado:** F5 – Notificação não enviada  
- **Descrição do teste:**  
Simular condição onde o sistema não consegue enviar o lembrete.
- **Resultado esperado:**  
O sistema registra a falha e tenta reenviar ou notifica o erro.

---
**Layssa S. Xavier R. Santos** 
<img width="1157" height="595" alt="image" src="https://github.com/user-attachments/assets/abd5e93a-790d-4a13-bc5c-c231f6a755ef" />

## Testes de Aceite

## T1 – Cadastro de Paciente com Validação de Idade
- **Requisito relacionado:** RF1
- **Descrição do teste:**  
  Cadastrar um paciente informando idade fora do padrão esperado (ex: negativa ou muito elevada).
- **Resultado esperado:**  
  O sistema valida o campo idade e impede o cadastro com valores inválidos.

---

## T2 – Associação de Múltiplos Cuidadores ao Paciente
- **Requisito relacionado:** RF2
- **Descrição do teste:**  
  Associar mais de um cuidador ao mesmo paciente.
- **Resultado esperado:**  
  O sistema permite múltiplos cuidadores vinculados ao paciente sem conflitos.

---

## T3 – Edição de Medicamento já Cadastrado
- **Requisito relacionado:** RF3
- **Descrição do teste:**  
  Alterar dose e horário de um medicamento já registrado.
- **Resultado esperado:**  
  O sistema atualiza corretamente os dados e mantém a consistência das informações.

---

## T4 – Consulta do Histórico de Administração
- **Requisito relacionado:** RF4
- **Descrição do teste:**  
  Acessar o histórico de administrações realizadas para um paciente.
- **Resultado esperado:**  
  O sistema exibe todas as administrações registradas corretamente.

---

## T5 – Cancelamento de Registro de Administração
- **Requisito relacionado:** RF5
- **Descrição do teste:**  
  Cancelar um registro de administração feito incorretamente.
- **Resultado esperado:**  
  O sistema remove o registro e atualiza o histórico sem inconsistências.

---

## Testes de Controle de Falhas

## TF1 – Falha ao Salvar Dados por Queda de Conexão
- **Modo de falha controlado:** F1 – Perda de dados
- **Descrição do teste:**  
  Simular queda de conexão durante o salvamento de dados do paciente.
- **Resultado esperado:**  
  O sistema evita perda de dados ou informa erro ao usuário.

---

## TF2 – Acesso com Permissão Insuficiente
- **Modo de falha controlado:** F2 – Acesso indevido
- **Descrição do teste:**  
  Tentar acessar dados de outro paciente com perfil sem permissão.
- **Resultado esperado:**  
  O sistema bloqueia o acesso e mantém a segurança das informações.

---

## TF3 – Atraso no Disparo de Notificações
- **Modo de falha controlado:** F3 – Atraso de notificação
- **Descrição do teste:**  
  Simular atraso no processamento de envio de alertas.
- **Resultado esperado:**  
  O sistema registra o atraso e tenta corrigir ou reenviar.

---

## TF4 – Registro Duplicado por Clique Rápido
- **Modo de falha controlado:** F4 – Duplicidade
- **Descrição do teste:**  
  Realizar múltiplos cliques rápidos no botão de registrar administração.
- **Resultado esperado:**  
  O sistema registra apenas uma ocorrência e bloqueia duplicidade.

---

## TF5 – Inserção de Caracteres Inválidos em Campos Numéricos
- **Modo de falha controlado:** F5 – Entrada inválida
- **Descrição do teste:**  
  Inserir letras ou símbolos em campos de dose do medicamento.
- **Resultado esperado:**  
  O sistema impede a entrada e exibe mensagem de validação.

**Gabriel Lanius Carletto**

<img width="2226" height="515" alt="image" src="https://github.com/user-attachments/assets/cfda79bd-cf8c-4eaa-9f3c-81c6c2540a12" />

## Testes de Aceite

## T1 – Cadastro de Paciente com Sucesso

- **Requisito relacionado:** RF1
- **Descrição do teste:**
Validar que o sistema permite cadastrar um paciente ao preencher todos os dados obrigatórios corretamente.
- **Resultado esperado:**
O paciente é salvo com sucesso e uma mensagem de confirmação é exibida.

## T2 – Associação de Cuidador ao Paciente

- **Requisito relacionado:** RF2
- **Descrição do teste:**
Verificar se é possível cadastrar um cuidador e associá-lo a um paciente existente.
- **Resultado esperado:**
O cuidador é vinculado ao paciente e passa a ter acesso às informações.

## T3 – Cadastro de Medicamento com Dados Válidos

- **Requisito relacionado:** RF3
- **Descrição do teste:**
Cadastrar um medicamento informando dose, frequência e horários válidos.
- **Resultado esperado:**
O medicamento é salvo corretamente e exibido na lista do paciente.

## T4 – Registro de Administração de Medicamento

- **Requisito relacionado:** RF4
- **Descrição do teste:**
Registrar a administração de um medicamento dentro da janela de tempo permitida.
- **Resultado esperado:**
O sistema registra a administração e atualiza o histórico.

## T5 – Envio de Lembrete no Horário Programado

- **Requisito relacionado:** RF4
- **Descrição do teste:**
Verificar se o sistema envia notificações no horário configurado para o medicamento.
- **Resultado esperado:**
Os cuidadores recebem o lembrete corretamente no horário definido.

## Testes de Controle de Falhas

## TF1 – Falha ao Cadastrar Paciente sem Dados Obrigatórios

- **Modo de falha controlado:** F1 – Dados incompletos
- **Descrição do teste:**
Tentar cadastrar um paciente sem preencher campos obrigatórios.
- **Resultado esperado:**
O sistema impede o cadastro e exibe mensagem de erro.

## TF2 – Falha na Associação de Cuidador Inexistente

- **Modo de falha controlado:** F2 – Associação inválida
- **Descrição do teste:**
Tentar associar um cuidador que não está cadastrado no sistema.
- **Resultado esperado:**
O sistema bloqueia a ação e informa erro.

## TF3 – Cadastro de Medicamento com Dados Inválidos

- **Modo de falha controlado:** F3 – Dados inconsistentes
- **Descrição do teste:**
Cadastrar medicamento sem dose ou horários definidos.
- **Resultado esperado:**
O sistema não permite salvar e alerta o usuário.

## TF4 – Registro Duplicado de Administração

- **Modo de falha controlado:** F4 – Duplicidade de registro
- **Descrição do teste:**
Tentar registrar duas administrações para o mesmo horário (teste de cliques rápidos ou concorrência).
- **Resultado esperado:**
O sistema impede a duplicidade e exibe um aviso ao usuário.

## TF5 – Falha no Envio de Notificação

- **Modo de falha controlado:** F5 – Notificação não enviada
- **Descrição do teste:**
Simular uma condição de erro no serviço de mensageria/push no momento do disparo.
- **Resultado esperado:**
O sistema registra a falha internamente e executa uma rotina de tentativa de reenvio ou gera um alerta de erro de sistema.

**Henrique Filizola Salmito Ramos**
# Monitoramento: Rastreabilidade

## Testes de Aceite e Controle de Falhas

---

## Testes de Aceite

### T1 – Configuração de Horários de Medicamento

**Requisito relacionado:** R1  

**Descrição do teste:**  
Validar que o sistema permite configurar múltiplos horários para um medicamento.  

**Resultado esperado:**  
Os horários são salvos corretamente e exibidos para o usuário.  

---

### T2 – Visualização da Lista de Medicamentos

**Requisito relacionado:** R2  

**Descrição do teste:**  
Verificar se o sistema exibe todos os medicamentos cadastrados para um paciente.  

**Resultado esperado:**  
A lista de medicamentos é exibida corretamente, com todas as informações associadas.  

---

### T3 – Atualização de Dados do Paciente

**Requisito relacionado:** R3  

**Descrição do teste:**  
Editar informações do paciente, como nome ou idade.  

**Resultado esperado:**  
Os dados são atualizados com sucesso e refletidos no sistema.  

---

### T4 – Configuração de Preferências de Notificação

**Requisito relacionado:** R4  

**Descrição do teste:**  
Alterar configurações de notificação (ativar/desativar alertas).  

**Resultado esperado:**  
O sistema salva as preferências e aplica corretamente nas notificações.  

---

### T5 – Consulta de Próximas Medicações

**Requisito relacionado:** R5  

**Descrição do teste:**  
Visualizar os próximos horários de medicamentos programados.  

**Resultado esperado:**  
O sistema exibe corretamente os horários futuros das medicações.  

---

## Testes de Controle de Falhas

### TF1 – Falha na Sincronização de Dados

**Modo de falha controlado:** F21  

**Descrição do teste:**  
Simular uso do sistema sem conexão e posterior reconexão.  

**Resultado esperado:**  
O sistema deve sincronizar os dados corretamente após restabelecer a conexão.  

---

### TF2 – Falha na Atualização de Medicamento

**Modo de falha controlado:** F22  

**Descrição do teste:**  
Editar um medicamento e verificar se a alteração não é aplicada corretamente.  

**Resultado esperado:**  
O sistema deve garantir a atualização em todas as telas ou indicar erro.  

---

### TF3 – Exclusão Incompleta de Medicamento

**Modo de falha controlado:** F23  

**Descrição do teste:**  
Excluir um medicamento e verificar se ainda restam dados associados.  

**Resultado esperado:**  
Todos os dados relacionados devem ser removidos corretamente.  

---

### TF4 – Falha no Registro de Notificações

**Modo de falha controlado:** F24  

**Descrição do teste:**  
Disparar notificações e verificar ausência no histórico.  

**Resultado esperado:**  
O sistema deve registrar todas as notificações no histórico corretamente.  

---

### TF5 – Falha ao Salvar Preferências do Usuário

**Modo de falha controlado:** F25  

**Descrição do teste:**  
Alterar configurações do usuário e reiniciar o sistema.  

**Resultado esperado:**  
As preferências devem permanecer salvas após reinício.  

---

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | F21 | F22 | F23 | F24 | F25 |
|------|----|----|----|----|----|-----|-----|-----|-----|-----|
| T1   | A  | -  | -  | -  | -  | -   | -   | -   | -   | -   |
| T2   | -  | A  | -  | -  | -  | -   | -   | -   | -   | -   |
| T3   | -  | -  | A  | -  | -  | -   | -   | -   | -   | -   |
| T4   | -  | -  | -  | A  | -  | -   | -   | -   | -   | -   |
| T5   | -  | -  | -  | -  | A  | -   | -   | -   | -   | -   |
| TF1  | -  | -  | -  | -  | -  | P   | -   | -   | -   | -   |
| TF2  | -  | -  | -  | -  | -  | -   | C   | -   | -   | -   |
| TF3  | -  | -  | -  | -  | -  | -   | -   | I   | -   | -   |
| TF4  | -  | -  | -  | -  | -  | -   | -   | -   | C   | -   |
| TF5  | -  | -  | -  | -  | -  | -   | -   | -   | -   | A   |

---

---

**Gustavo da Silva Corrêa**

<img width="1593" height="394" alt="{679EEA29-5BA5-4439-B3F3-9631DB3A03BD}" src="https://github.com/user-attachments/assets/3f3afd79-4b9d-42ff-8958-5b89216e3df9" />

## Testes de Aceite e Controle de Falhas

## Testes de Aceite

## T1 – Cadastro de Paciente Exige Cuidador Vinculado

* **Requisito relacionado:** RF1
* **Descrição do teste:**
  Tentar finalizar o cadastro de um paciente sem associar nenhum cuidador.
* **Resultado esperado:**
  O sistema rejeita o cadastro e exibe mensagem informando que ao menos um cuidador deve ser vinculado.

---

## T2 – Cadastro de Cuidador com E-mail Válido

* **Requisito relacionado:** RF2
* **Descrição do teste:**
  Cadastrar um cuidador informando e-mail em formato válido (ex: nome@dominio.com).
* **Resultado esperado:**
  O cuidador é salvo com sucesso e associado ao paciente correspondente.

---

## T3 – Cadastro de Medicamento com Horário Válido

* **Requisito relacionado:** RF3
* **Descrição do teste:**
  Cadastrar um medicamento informando horário no formato HH:MM dentro do intervalo permitido (00:00 a 23:59).
* **Resultado esperado:**
  O medicamento é salvo corretamente com o horário programado e exibido na lista do paciente.

---

## T4 – Registro de Administração Dentro da Janela de Tolerância

* **Requisito relacionado:** RF4
* **Descrição do teste:**
  Registrar a administração de um medicamento dentro da janela de tolerância definida para o horário programado.
* **Resultado esperado:**
  O sistema aceita o registro e atualiza o histórico de administrações corretamente.

---

## T5 – Bloqueio de Remoção do Único Cuidador

* **Requisito relacionado:** RF2
* **Descrição do teste:**
  Tentar remover o único cuidador associado a um paciente.
* **Resultado esperado:**
  O sistema bloqueia a operação e informa que o paciente deve ter ao menos um cuidador vinculado.

---

## Testes de Controle de Falhas

## TF1 – Rejeição de Cadastro de Paciente sem Cuidador

* **Modo de falha controlado:** F26 – Cadastro de paciente aceito sem nenhum cuidador associado
* **Descrição do teste:**
  Enviar requisição de cadastro de paciente sem nenhum cuidador e verificar se o sistema retorna erro.
* **Resultado esperado:**
  O sistema retorna HTTP 422 e impede a criação do paciente.

---

## TF2 – Rejeição de E-mail com Formato Inválido

* **Modo de falha controlado:** F27 – E-mail do cuidador aceito com formato inválido
* **Descrição do teste:**
  Enviar e-mails inválidos (sem @, sem domínio, com espaços) no cadastro de cuidador.
* **Resultado esperado:**
  O sistema retorna HTTP 400 para cada formato inválido e não persiste o registro.

---

## TF3 – Rejeição de Horário de Medicamento Fora do Formato

* **Modo de falha controlado:** F28 – Horário de administração aceito com formato inválido
* **Descrição do teste:**
  Enviar horários inválidos (24:00, -01:00, texto livre) no cadastro de medicamento.
* **Resultado esperado:**
  O sistema retorna HTTP 400 e não salva o medicamento com horário inválido.

---

## TF4 – Rejeição de Administração Fora da Janela de Tolerância

* **Modo de falha controlado:** F29 – Registro de administração aceito fora da janela de tolerância
* **Descrição do teste:**
  Registrar administração de medicamento fora da janela de tolerância do horário programado.
* **Resultado esperado:**
  O sistema retorna HTTP 422 e não registra a administração fora do período permitido.

---

## TF5 – Bloqueio de Remoção do Último Cuidador

* **Modo de falha controlado:** F30 – Remoção do único cuidador associado a um paciente aceita sem bloqueio
* **Descrição do teste:**
  Tentar remover via API o único cuidador vinculado a um paciente.
* **Resultado esperado:**
  O sistema retorna HTTP 422 e mantém o vínculo intacto, impedindo que o paciente fique sem responsável.

---

---

***Júlia Barros Ferraz***

<img width="1593" height="394" alt="Tabela_Rastreabilidade (2)" src="https://github.com/user-attachments/assets/3ba91c95-262d-4b5c-b7e5-6dffc92b394e" />

---
## Testes de Aceite e Controle de Falhas
---

### Testes de Aceite

---

### T1 – Confirmação Intencional de Dose 
 
*Requisito relacionado:* R1  
*Descrição do teste:* Validar que o sistema registra apenas confirmações de dose originadas de clique intencional do usuário, ignorando toques acidentais, eventos fantasma ou comandos indevidos de acessibilidade.  
*Resultado esperado:* Apenas cliques intencionais geram registro no histórico.

---

### T2 – Bloqueio de Registro Duplicado
 
*Requisito relacionado:* R2  
*Descrição do teste:* Tentar registrar a mesma dose para o mesmo horário mais de uma vez, incluindo cenários com usuários diferentes (paciente e cuidador) e após reinício do aplicativo.  
*Resultado esperado:* O sistema rejeita o segundo registro com mensagem clara (ex.: "Dose já registrada para este horário").

---

### T3 – Exportação Completa de Relatório Semanal 
 
*Requisito relacionado:* R3  
*Descrição do teste:* Solicitar exportação do relatório semanal em PDF/CSV para um paciente com volume médio e extremo de medicações.  
*Resultado esperado:* O arquivo é gerado sem timeout, sem truncamento de dados, e com formatação legível.

---

### T4 – Alerta para Medicamento Vencido 

*Requisito relacionado:* R4  
*Descrição do teste:* Tentar registrar administração de medicamento com data de validade vencida (1 dia, 30 dias).  
*Resultado esperado:* O sistema emite alerta crítico e bloqueia o registro ou exige confirmação forçada.

---

### T5 – Alerta Preditivo de Bateria Fraca  

*Requisito relacionado:* R5  
*Descrição do teste:* Simular níveis críticos de bateria (10%, 5%, 1%) antes de horários de alarme programados.  
*Resultado esperado:* O sistema emite alertas diferenciados conforme o nível e, após recarga, informa alarmes perdidos.

---

### Testes de Controle de Falhas

---

### TF1 – Falso Positivo no Registro de Dose 
 
*Modo de falha controlado:* F1  
*Descrição do teste:* Simular toques acidentais, sobreposição de elementos da interface e comandos de leitor de tela na tela de confirmação de dose.  
*Resultado esperado:* Nenhum registro indevido é armazenado no histórico; apenas cliques intencionais são aceitos.

---

### TF2 – Duplicidade de Registro Permitida  

*Modo de falha controlado:* F2  
*Descrição do teste:* Tentar registrar duas vezes a mesma dose para o mesmo horário, inclusive com usuários diferentes e após reinício do app.  
*Resultado esperado:* O sistema rejeita o segundo registro com código de erro HTTP 409 ou mensagem equivalente.

---

### TF3 – Relatório Semanal Incompleto ou Truncado
 
*Modo de falha controlado:* F3  
*Descrição do teste:* Gerar relatório semanal com volume extremo de dados (15 medicamentos/dia por 7 dias) e verificar integridade do arquivo exportado.  
*Resultado esperado:* O relatório contém todos os registros, sem linhas cortadas ou dados ausentes.

--- 

### TF4 – Ausência de Alerta para Medicamento Vencido 

*Modo de falha controlado:* F4  
*Descrição do teste:* Tentar registrar administração de medicamento com validade vencida (ontem e há 30 dias).  
*Resultado esperado:* O sistema exibe alerta crítico visível e impede o registro ou exige confirmação explícita.

---

### TF5 – Bateria Descarga sem Alerta Prévio
  
*Modo de falha controlado:* F5  
*Descrição do teste:* Simular níveis de bateria decrescentes (20% → 10% → 5% → 1% → desligamento) e verificar alarmes e alertas.  
*Resultado esperado:* Alertas prévios são emitidos a partir de 10%; após reinício, sistema informa quais alarmes foram perdidos.

---

