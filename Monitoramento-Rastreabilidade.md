<html>
<body>
<!--StartFragment-->
TESTE | R1 | R2 | R3 | R4 | F1 | F2 | F3 | F4 | F5
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
T1 | A | - | - | - | - | - | - | - | -
T2 | - | A | - | - | - | - | - | - | -
T3 | - | - | R | - | - | - | - | - | -
T4 | - | - | - | A | - | - | - | - | -
TF1 | - | - | - | - | A | - | - | - | -
TF2 | - | - | - | - | - | A | - | - | -
TF3 | - | - | - | - | - | - | A | - | -
TF4 | - | - | - | - | - | - | - | R | -
TF5 | - | - | - | - | - | - | - | - | A


<!-- notionvc: 7811cbdb-6231-4362-837d-5373406c0252 --><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->
TESTE | R1 | R2 | R3 | R4 | F1 | F2 | F3 | F4 | F5
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
T1 | A | - | - | - | - | - | - | - | -
T2 | - | A | - | - | - | - | - | - | -
T3 | - | - | R | - | - | - | - | - | -
T4 | - | - | - | A | - | - | - | - | -
TF1 | - | - | - | - | A | - | - | - | -
TF2 | - | - | - | - | - | A | - | - | -
TF3 | - | - | - | - | - | - | A | - | -
TF4 | - | - | - | - | - | - | - | R | -
TF5 | - | - | - | - | - | - | - | - | A


<!-- notionvc: 7811cbdb-6231-4362-837d-5373406c0252 --><!--EndFragment-->
</body>
</html>

# Leonardo Gomes Campos:

Testes de Aceite (T)

T1 – Cadastro de paciente
Verifica se é possível cadastrar paciente com dados obrigatórios corretamente.

T2 – Cadastro de medicamento
Verifica se o sistema permite cadastrar medicamento com nome, dose, frequência e horário.

T3 – Registro de administração
Verifica se o cuidador consegue registrar que administrou o medicamento.

T4 – Consulta de histórico
Verifica se o sistema exibe corretamente o histórico de medicações.

T5 – Notificação de lembrete
Verifica se o sistema envia lembrete no horário correto (±5s).

Testes de Controle de Falha (TF)

TF1 – Falha de persistência de dados
Simula falha ao salvar medicação (queda de banco).

TF2 – Acesso não autorizado
Tenta acessar dados sem autenticação.

TF3 – Notificação atrasada
Simula atraso no envio de lembrete.

TF4 – Duplicidade de dose
Simula dois cuidadores registrando o mesmo medicamento ao mesmo tempo.

TF5 – Erro de input (dosagem inválida)
Insere valores inválidos (ex: dose negativa ou texto).

Requisitos (R)
R1: Cadastro de paciente
R2: Cadastro de medicamento
R3: Registro de administração
R4: Consulta de histórico
R5: Notificação de lembrete
Modos de Falha (F)
F1: Perda de dados
F2: Acesso indevido
F3: Atraso de notificação
F4: Duplicidade de registro
F5: Entrada inválida

<img width="486" height="299" alt="{6BA54999-078D-4A35-BE1B-592AF72450AE}" src="https://github.com/user-attachments/assets/842d2157-27df-447b-ac8a-1fcf2d5669e6" />

