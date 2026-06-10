# Segundo Teste de Interface de Usuário

## Modelagem de Teste Web - Tabela de Decisão

### Interface Testada

Tela de login local.

URL inicial:

http://localhost:8081

---

## Tabela de Decisão

| Condição / Regra | CT02-01 | CT02-02 | CT02-03 | CT02-04 | CT02-05 |
|---|---|---|---|---|---|
| Email preenchido | S | N | S | S | S |
| Senha preenchida | S | N | N | S | S |
| Email possui @ | S | - | N | S | S |
| Usuário cadastrado | S | - | - | N | S |
| Senha correta | S | - | - | - | N |
| Resultado esperado | Login realizado | Campos obrigatórios | Email inválido | Usuário não encontrado | Senha incorreta |

---

## Casos de Teste Derivados

### CT02-01 - Login com dados válidos

| Campo | Valor |
|---|---|
| Email | admin@email.com |
| Senha | 123456 |
| Resultado esperado | Login realizado com sucesso |

---

### CT02-02 - Campos obrigatórios

| Campo | Valor |
|---|---|
| Email | vazio |
| Senha | vazio |
| Resultado esperado | Email e senha obrigatórios |

---

### CT02-03 - Email inválido

| Campo | Valor |
|---|---|
| Email | adminemail.com |
| Senha | 123456 |
| Resultado esperado | Email inválido |

---

### CT02-04 - Usuário inexistente

| Campo | Valor |
|---|---|
| Email | teste@email.com |
| Senha | 123456 |
| Resultado esperado | Usuário não encontrado |

---

### CT02-05 - Senha incorreta

| Campo | Valor |
|---|---|
| Email | admin@email.com |
| Senha | 111111 |
| Resultado esperado | Senha incorreta |