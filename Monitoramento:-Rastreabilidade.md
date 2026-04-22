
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