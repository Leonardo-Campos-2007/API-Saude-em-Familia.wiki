
RF1 — Cadastrar paciente

Classificação: Funcional
Prioridade: Alta
Referência: HdU1; RdN1

HdU1: Maria cadastra seu pai João como paciente.
RdN1: Todo cuidado deve estar vinculado a um paciente registrado.

Descrição (ênfase no sistema):
O sistema deve permitir o cadastro de um paciente para que o controle de medicamentos e o histórico de administrações sejam vinculados a esse paciente.

Critério de aceitação (Gherkin):

Cenário: Cadastro de paciente com sucesso dado que o cuidador está na tela de cadastro de paciente quando ele preenche os dados obrigatórios do paciente
e confirma o cadastro então o sistema deve salvar o paciente e exibir uma mensagem de sucesso
------------------------------------------------------
RF2 — Cadastrar cuidador e associar ao paciente

Classificação: Funcional
Prioridade: Alta
Referência: HdU1; RdN2

HdU1: Maria adiciona familiares responsáveis pelo cuidado.
RdN2: Um paciente pode ter múltiplos cuidadores associados.

Descrição (ênfase no sistema):
O sistema deve permitir cadastrar cuidadores e associá-los a um paciente, para viabilizar o cuidado compartilhado e a visualização conjunta das informações.

Critério de aceitação (Gherkin):
Cenário: Associação de cuidador ao paciente
Dado que existe um paciente cadastrado
Quando o cuidador adiciona um familiar como cuidador do paciente
Então o sistema deve associar o cuidador ao paciente
E permitir que ele acesse as informações do paciente
--------------------------------------------------------
RF3 — Cadastrar medicamento com validação de dados e controle de duplicidade
Classificação: Funcional
Prioridade: Alta
Referência: HdU1; RdN3.

HdU1: Maria registra os medicamentos com dosagens e horários.
RdN3: Medicamento deve possuir dose e horários definidos.

Descrição:
O sistema deve permitir o cadastro de medicamentos vinculados ao paciente, registrando dose, frequência e horários de administração, com validações para evitar duplicidade e garantir a integridade dos dados.

Critério de aceitação (Gherkin):
Cenário: Cadastro de medicamento com horários definidos
Dado que existe um paciente cadastrado
Quando o cuidador cadastra um medicamento com dose e horários
Então o sistema deve salvar o medicamento vinculado ao paciente
E exibir o medicamento na lista do paciente
----------------------------------------------------------------
RF4 — Registrar administração de medicamento com controle de horário e impedir duplicidade
Classificação: Funcional
Prioridade: Alta
Referência: HdU1; RdN4.

HdU1: permite registrar cada administração realizada.
RdN4: O sistema deve manter um histórico de administrações.

Descrição:
O sistema deve permitir o registro da administração do medicamento pelos cuidadores, validando o horário dentro de uma janela de tolerância e impedindo múltiplos registros para o mesmo horário.

Critério de aceitação (Gherkin):
Cenário: Lembrete enviado no horário do medicamento
Dado que existe um medicamento cadastrado com horário programado
E existem cuidadores associados ao paciente
Quando chega o horário programado do medicamento
Então o sistema deve enviar um lembrete aos cuidadores