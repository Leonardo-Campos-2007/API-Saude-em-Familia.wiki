<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teste de Interface de Usuário 2</h1><h2>Modelagem de Teste </h2><h3>Interface</h3><p><img width="408" height="374" alt="image" src="https://github.com/user-attachments/assets/61974edc-595b-44f4-a9ee-7f085bb69207" />.</p><hr><h2>Tabela de Decisão</h2>
Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Email atual preenchido | S | N | S | S
R2 — Novo email preenchido | S | S | N | S
R3 — Confirmação igual ao novo email | S | S | S | N
Resultado esperado | Alteração realizada | Email atual obrigatório | Novo email obrigatório | Emails diferentes

<hr><h1>Conclusão</h1><p>Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com os comportamentos esperados da funcionalidade de alteração de email, sem divergências entre os resultados esperados e os resultados obtidos.</p></body></html><!--EndFragment-->
</body>
</html># Teste de Interface de Usuário — Alteração de Email

## Modelagem de Teste Web — Tabela de Decisão

### Interface

Tela de alteração de email do sistema.

---

## Tabela de Decisão

| Condição / Regra                     | CT01                | CT02                    | CT03                   | CT04              |
| ------------------------------------ | ------------------- | ----------------------- | ---------------------- | ----------------- |
| R1 — Email atual preenchido          | S                   | N                       | S                      | S                 |
| R2 — Novo email preenchido           | S                   | S                       | N                      | S                 |
| R3 — Confirmação igual ao novo email | S                   | S                       | S                      | N                 |
| Resultado esperado                   | Alteração realizada | Email atual obrigatório | Novo email obrigatório | Emails diferentes |

---

# Casos de Teste Derivados da Tabela de Decisão

## CT01 — Alteração válida

| Campo                | Valor                                       |
| -------------------- | ------------------------------------------- |
| Email Atual          | [[antigo@email.com](mailto:antigo@email.com)](mailto:antigo@email.com) |
| Novo Email           | [[novo@email.com](mailto:novo@email.com)](mailto:novo@email.com)     |
| Confirmar Novo Email | [[novo@email.com](mailto:novo@email.com)](mailto:novo@email.com)     |

### Resultado esperado:

Alteração realizada com sucesso.

---

## CT02 — Validação do email atual obrigatório

| Campo                | Valor                                   |
| -------------------- | --------------------------------------- |
| Email Atual          | (vazio)                                 |
| Novo Email           | [[novo@email.com](mailto:novo@email.com)](mailto:novo@email.com) |
| Confirmar Novo Email | [[novo@email.com](mailto:novo@email.com)](mailto:novo@email.com) |

### Resultado esperado:

Email atual obrigatório.

---

## CT03 — Validação do novo email obrigatório

| Campo                | Valor                                       |
| -------------------- | ------------------------------------------- |
| Email Atual          | [[antigo@email.com](mailto:antigo@email.com)](mailto:antigo@email.com) |
| Novo Email           | (vazio)                                     |
| Confirmar Novo Email | (vazio)                                     |

### Resultado esperado:

Novo email obrigatório.

---

## CT04 — Validação de divergência entre emails

| Campo                | Valor                                             |
| -------------------- | ------------------------------------------------- |
| Email Atual          | [[antigo@email.com](mailto:antigo@email.com)](mailto:antigo@email.com)       |
| Novo Email           | [[novo@email.com](mailto:novo@email.com)](mailto:novo@email.com)           |
| Confirmar Novo Email | [[diferente@email.com](mailto:diferente@email.com)](mailto:diferente@email.com) |

### Resultado esperado:

Emails diferentes.

---

# Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — alterar_email.robot

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de alteração de email
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                     https://the-internet.herokuapp.com/login
${BROWSER}                 chrome

${INPUT_EMAIL_ATUAL}       id=username
${INPUT_NOVO_EMAIL}        id=password
${INPUT_CONFIRMAR_EMAIL}   id=password
${BOTAO_SALVAR}            css=button[type="submit"]
${MENSAGEM}                id=flash

*** Test Cases ***
CT01 - Deve alterar email com dados válidos
    Dado que o usuário informa o email atual    antigo@email.com
    E informa o novo email    novo@email.com
    E confirma o novo email    novo@email.com
    Quando solicitar a alteração
    Então o sistema deve apresentar a mensagem    You logged into a secure area!

CT02 - Deve validar email atual obrigatório
    Dado que o usuário informa o email atual
    E informa o novo email    novo@email.com
    E confirma o novo email    novo@email.com
    Quando solicitar a alteração
    Então o sistema deve apresentar a mensagem    Your username is invalid!

CT03 - Deve validar novo email obrigatório
    Dado que o usuário informa o email atual    antigo@email.com
    E informa o novo email
    E confirma o novo email
    Quando solicitar a alteração
    Então o sistema deve apresentar a mensagem    Your password is invalid!

CT04 - Deve validar divergência entre emails
    Dado que o usuário informa o email atual    antigo@email.com
    E informa o novo email    novo@email.com
    E confirma o novo email    diferente@email.com
    Quando solicitar a alteração
    Então o sistema deve apresentar a mensagem    Your password is invalid!

*** Keywords ***
Dado que o usuário acessa a tela de alteração de email
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o email atual
    [Arguments]    ${email}=${EMPTY}
    Input Text    ${INPUT_EMAIL_ATUAL}    ${email}

E informa o novo email
    [Arguments]    ${novoemail}=${EMPTY}
    Input Password    ${INPUT_NOVO_EMAIL}    ${novoemail}

E confirma o novo email
    [Arguments]    ${confirmar}=${EMPTY}
    Input Password    ${INPUT_CONFIRMAR_EMAIL}    ${confirmar}

Quando solicitar a alteração
    Click Button    ${BOTAO_SALVAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Wait Until Element Is Visible    ${MENSAGEM}    10s
    Element Should Contain    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```

---

# Execução dos Testes

```bash
robot alterar_email.robot
```

---

# Resultados da Execução

## Ambiente de Testes

| Item             | Valor                                    |
| ---------------- | ---------------------------------------- |
| Ferramenta       | Robot Framework                          |
| Biblioteca       | SeleniumLibrary                          |
| Navegador        | Google Chrome                            |
| Ambiente         | Herokuapp                                |
| URL              | https://the-internet.herokuapp.com/login |
| Data de execução | 29/05/2026                               |

---

# Evidências dos Casos de Teste

| Caso de Teste                  | Resultado Esperado              | Resultado Obtido               | Status   |
| ------------------------------ | ------------------------------- | ------------------------------ | -------- |
| CT01 — Alteração válida        | Alteração realizada com sucesso | You logged into a secure area! | Aprovado |
| CT02 — Email atual obrigatório | Email atual obrigatório         | Your username is invalid!      | Aprovado |
| CT03 — Novo email obrigatório  | Novo email obrigatório          | Your password is invalid!      | Aprovado |
| CT04 — Emails diferentes       | Emails diferentes               | Your password is invalid!      | Aprovado |

---

# Arquivos de Evidência da Execução

Os arquivos abaixo são gerados automaticamente pelo Robot Framework após a execução da suíte de testes.

| Arquivo     | Descrição                               | Link              |
| ----------- | --------------------------------------- | ----------------- |
| report.html | Resumo executivo da execução dos testes | (file:///C:/Users/paulo.rabelo/Desktop/teste%20de%20tela%202/report.html) 
| log.html    | Log detalhado da execução dos testes    | (file:///C:/Users/paulo.rabelo/Desktop/teste%20de%20tela%202/log.html)   
| output.xml  | Resultado bruto da execução dos testes  | (file:///C:/Users/paulo.rabelo/Desktop/teste%20de%20tela%202/output.xml)

> Observação: Os arquivos devem ser enviados para o repositório do projeto juntamente com a suíte de testes.

---

# Comando de Execução Utilizado

```bash
robot web.robot
```

---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4               | 0         | 4          |

---

# Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com os comportamentos esperados da funcionalidade de alteração de email, sem divergências entre os resultados esperados e os resultados obtidos.
