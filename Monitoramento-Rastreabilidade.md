# Henrique Filizola Salmito Ramos 

Página: Monitoramento: Rastreabilidade
* Requisitos (R)
R1: Usuário deve enviar mensagens
R2: Usuário deve receber mensagens em tempo real
R3: Sistema deve armazenar mensagens
R4: Sistema deve exibir mensagens corretamente
R5: Usuário deve autenticar no sistema

* Modos de Falha (F)
F1: Mensagem não enviada
F2: Mensagem não recebida
F3: Mensagem não salva
F4: Mensagens fora de ordem
F5: Falha na autenticação

*  Matriz de Rastreabilidade
| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|-------|----|----|----|----|----|----|----|----|----|----|
| T1    | A  | -  | -  | -  | -  | A  | -  | -  | -  | -  |
| T2    | -  | C  | -  | -  | -  | -  | C  | -  | -  | -  |
| T3    | -  | -  | I  | -  | -  | -  | -  | I  | -  | -  |
| T4    | -  | -  | -  | A  | -  | -  | -  | -  | A  | -  |
| T5    | -  | -  | -  | -  | A  | -  | -  | -  | -  | A  |
| TF1   | -  | -  | -  | -  | -  | P  | -  | -  | -  | -  |
| TF2   | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  |
| TF3   | -  | -  | -  | -  | -  | -  | -  | C  | -  | -  |
| TF4   | -  | -  | -  | -  | -  | -  | -  | -  | C  | -  |
| TF5   | -  | -  | -  | -  | -  | -  | -  | -  | -  | R  |

* Legenda
P: Pendente
C: Em construção
I: Implementado
A: Aprovado
R: Reprovado
-: Não se aplica 

# Leonardo Gomes Campos:

5 Testes de Aceite

TA01 — Cadastrar paciente com sucesso
Dado que o usuário esteja autenticado
Quando preencher os dados do paciente corretamente e confirmar
Então o paciente deve ser salvo e exibido na lista.

TA02 — Cadastrar medicamento com sucesso
Dado que exista um paciente cadastrado
Quando informar nome, dosagem, frequência e horários do medicamento
Então o medicamento deve ser registrado corretamente.

TA03 — Registrar administração realizada
Dado que exista um medicamento ativo para o paciente
Quando o cuidador marcar a medicação como administrada
Então o sistema deve salvar data, horário e responsável.

TA04 — Consultar histórico de administrações
Dado que existam registros salvos
Quando o usuário acessar o histórico
Então o sistema deve listar as administrações realizadas.

TA05 — Receber lembrete no horário correto
Dado que exista um medicamento com horário programado
Quando o horário configurado for atingido
Então o sistema deve enviar a notificação de lembrete.

5 Testes de Controle de Falha

TF01 — Cadastro de paciente com campo obrigatório vazio
Dado que o usuário tente salvar um paciente sem preencher um campo obrigatório
Então o sistema deve impedir o cadastro e exibir mensagem de erro.

TF02 — Cadastro de medicamento com dosagem inválida
Dado que o usuário informe uma dosagem incorreta ou vazia
Então o sistema deve rejeitar o registro e alertar o erro.

TF03 — Registro de administração duplicado
Dado que um medicamento já tenha sido marcado como administrado no mesmo horário
Quando o usuário tentar registrar novamente
Então o sistema deve bloquear a duplicidade.

TF04 — Acesso sem autorização
Dado que um usuário não autenticado tente acessar dados do paciente
Então o sistema deve negar o acesso.

TF05 — Falha no envio de notificação
Dado que o sistema não consiga enviar o lembrete no horário previsto
Então a falha deve ser registrada em log e o usuário deve ser informado.
