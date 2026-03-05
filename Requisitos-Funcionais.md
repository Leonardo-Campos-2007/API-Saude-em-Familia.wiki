                                                            Saúde em Família

RF1 — Cadastrar paciente

Classificação: Funcional
Prioridade: Alta
Referência: HdU1; RdN1

HdU1: Maria cadastra seu pai João como paciente.
RdN1: Todo cuidado deve estar vinculado a um paciente registrado.

Descrição (ênfase no sistema):
O sistema deve permitir o cadastro de um paciente para que o controle de medicamentos e o histórico de administrações sejam vinculados a esse paciente.

Critério de aceitação (Gherkin):
Cenário: Cadastro de paciente com sucesso
Dado que o cuidador está na tela de cadastro de paciente
Quando ele preenche os dados obrigatórios do paciente
E confirma o cadastro
Então o sistema deve salvar o paciente
E exibir uma mensagem de sucesso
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
RF3 — Cadastrar medicamento do paciente com dose e horários

Classificação: Funcional
Prioridade: Alta
Referência: HdU1; RdN3

HdU1: Maria registra os medicamentos com dosagens e horários.
RdN3: Medicamento deve possuir dose e horários definidos.

Descrição (ênfase no sistema):
O sistema deve permitir o cadastro de medicamentos vinculados ao paciente, registrando dose, frequência e horários de administração.

Critério de aceitação (Gherkin):
Cenário: Cadastro de medicamento com horários definidos
Dado que existe um paciente cadastrado
Quando o cuidador cadastra um medicamento com dose e horários
Então o sistema deve salvar o medicamento vinculado ao paciente
E exibir o medicamento na lista do paciente
----------------------------------------------------------------
RF4 — Enviar lembretes automáticos de horários

Classificação: Funcional
Prioridade: Alta
Referência: HdU1; RdN4

HdU1: O sistema envia lembretes automáticos.
RdN4: O sistema deve alertar os cuidadores sobre horários programados.

Descrição (ênfase no sistema):
O sistema deve gerar e enviar lembretes automáticos aos cuidadores associados ao paciente nos horários configurados para cada medicamento.

Critério de aceitação (Gherkin):
Cenário: Lembrete enviado no horário do medicamento
Dado que existe um medicamento cadastrado com horário programado
E existem cuidadores associados ao paciente
Quando chega o horário programado do medicamento
Então o sistema deve enviar um lembrete aos cuidadores