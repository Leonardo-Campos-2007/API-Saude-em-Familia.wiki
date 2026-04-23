# Caso de Teste Gustavo

---

## CT-G01 – E-mail do cuidador com formato válido

**ID do Teste:** CT-G01
**Tipo:** Controle de Falha
**Técnica:** Partição de Equivalência

**Descrição:**
Verificar que o sistema aceita e-mails válidos e rejeita e-mails inválidos no cadastro de cuidador.

**Pré-condição:**
Paciente cadastrado no sistema.

**Entrada:**

| Classe | Valor de entrada | Válido? |
|--------|-----------------|---------|
| E-mail com formato correto | gustavo@email.com | Sim |
| E-mail sem @ | gustavoemail.com | Não |
| E-mail sem domínio | gustavo@ | Não |
| E-mail com espaço | gustavo @email.com | Não |

**Passos:**
1. Acessar endpoint POST /cuidadores
2. Enviar cada valor da tabela no campo e-mail
3. Verificar resposta do sistema

**Resultado Esperado:**
- E-mail válido: HTTP 201, cuidador criado
- E-mails inválidos: HTTP 400 com mensagem de erro

**Modo de Falha Relacionado:** F27

---

## CT-G02 – Cadastro de paciente sem cuidador associado

**ID do Teste:** CT-G02
**Tipo:** Controle de Falha
**Técnica:** Partição de Equivalência

**Descrição:**
Verificar que o sistema rejeita o cadastro de paciente quando nenhum cuidador é informado.

**Pré-condição:**
Nenhum pré-requisito além de acesso ao sistema.

**Entrada:**

| Classe | Valor de entrada | Válido? |
|--------|-----------------|---------|
| Com cuidador associado | cuidador_id: 1 | Sim |
| Sem cuidador associado | cuidador_id: null / ausente | Não |

**Passos:**
1. Acessar endpoint POST /pacientes
2. Enviar requisição sem o campo cuidador_id
3. Verificar resposta do sistema

**Resultado Esperado:**
- Com cuidador: HTTP 201, paciente criado
- Sem cuidador: HTTP 422 com mensagem informando obrigatoriedade

**Modo de Falha Relacionado:** F26

---

## CT-G03 – Horário de medicamento nos limites do intervalo válido

**ID do Teste:** CT-G03
**Tipo:** Controle de Falha
**Técnica:** Análise de Valor de Borda

**Descrição:**
Verificar o comportamento do sistema nos valores limites do campo horário de administração.

**Pré-condição:**
Paciente e medicamento em processo de cadastro.

**Entrada:**

| Valor | Situação |
|-------|----------|
| 00:00 | Limite inferior válido |
| 00:01 | Logo acima do limite inferior |
| 23:58 | Logo abaixo do limite superior |
| 23:59 | Limite superior válido |
| 24:00 | Fora do limite (inválido) |
| -01:00 | Abaixo do limite (inválido) |

**Passos:**
1. Acessar endpoint POST /medicamentos
2. Enviar cada valor no campo horario
3. Verificar resposta do sistema

**Resultado Esperado:**
- 00:00 e 23:59: HTTP 201, medicamento criado
- 00:01 e 23:58: HTTP 201, medicamento criado
- 24:00 e -01:00: HTTP 400 com mensagem de erro

**Modo de Falha Relacionado:** F28

---

## CT-G04 – Registro de administração nos limites da janela de tolerância

**ID do Teste:** CT-G04
**Tipo:** Controle de Falha
**Técnica:** Análise de Valor de Borda

**Descrição:**
Verificar o comportamento do sistema ao registrar administração exatamente nos limites da janela de tolerância (±30 minutos do horário programado).

**Pré-condição:**
Medicamento cadastrado com horário programado às 08:00.

**Entrada:**

| Valor | Situação |
|-------|----------|
| 07:29 | 1 minuto fora da janela (inválido) |
| 07:30 | Limite inferior da janela (válido) |
| 07:31 | Logo dentro da janela (válido) |
| 08:29 | Logo abaixo do limite superior (válido) |
| 08:30 | Limite superior da janela (válido) |
| 08:31 | 1 minuto fora da janela (inválido) |

**Passos:**
1. Acessar endpoint POST /administracoes
2. Enviar cada horário de registro
3. Verificar resposta do sistema

**Resultado Esperado:**
- 07:30 a 08:30: HTTP 201, registro aceito
- 07:29 e 08:31: HTTP 422, registro rejeitado

**Modo de Falha Relacionado:** F29

---

## CT-G05 – Remoção de cuidador com e sem outros vínculos ativos

**ID do Teste:** CT-G05
**Tipo:** Controle de Falha
**Técnica:** Tabela de Decisão

**Descrição:**
Verificar o comportamento do sistema ao tentar remover um cuidador, considerando se há outros cuidadores vinculados ao paciente.

**Pré-condição:**
Paciente cadastrado com pelo menos um cuidador associado.

**Entrada:**

| Condição | Há outros cuidadores? | Resultado esperado |
|----------|-----------------------|-------------------|
| Remover cuidador | Sim | HTTP 200, remoção permitida |
| Remover cuidador | Não (único) | HTTP 422, remoção bloqueada |

**Passos:**
1. Acessar endpoint DELETE /pacientes/{id}/cuidadores/{cuidador_id}
2. Executar com paciente que tem 2 cuidadores — remover um
3. Executar com paciente que tem apenas 1 cuidador — tentar remover

**Resultado Esperado:**
- Com outros cuidadores: HTTP 200, vínculo removido com sucesso
- Único cuidador: HTTP 422 com mensagem informando impossibilidade

**Modo de Falha Relacionado:** F30

---

## CT-G06 – Cadastro de medicamento com combinações de campos obrigatórios

**ID do Teste:** CT-G06
**Tipo:** Aceite
**Técnica:** Tabela de Decisão

**Descrição:**
Verificar o comportamento do sistema para diferentes combinações de preenchimento dos campos obrigatórios do medicamento (nome, dose, horário).

**Pré-condição:**
Paciente cadastrado no sistema.

**Entrada:**

| Cenário | Nome | Dose | Horário | Resultado esperado |
|---------|------|------|---------|-------------------|
| 1 | Preenchido | Preenchida | Preenchido | HTTP 201 – cadastro realizado |
| 2 | Ausente | Preenchida | Preenchido | HTTP 400 – erro de validação |
| 3 | Preenchido | Ausente | Preenchido | HTTP 400 – erro de validação |
| 4 | Preenchido | Preenchida | Ausente | HTTP 422 – erro de validação |
| 5 | Ausente | Ausente | Ausente | HTTP 400 – erro de validação |

**Passos:**
1. Acessar endpoint POST /medicamentos
2. Enviar cada combinação da tabela
3. Verificar resposta do sistema para cada cenário

**Resultado Esperado:**
Somente o cenário 1 resulta em criação bem-sucedida. Todos os demais retornam erro com mensagem descritiva.

**Modo de Falha Relacionado:** F28, F14