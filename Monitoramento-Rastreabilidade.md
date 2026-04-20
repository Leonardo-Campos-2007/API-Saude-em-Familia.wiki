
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


