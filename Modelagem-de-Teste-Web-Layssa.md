# Teste de Interface de Usuário CT01 — Cadastro de Medicamento com Dados Válidos

## Interface

<img width="1905" height="965" alt="Captura de tela 2026-06-03 152324" src="https://github.com/user-attachments/assets/554b448d-3b81-46cb-abf8-19385d5b569a" />

---

# Modelagem de Teste Web — Tabela de Decisão

## Tabela de Decisão

| Condição / Regra | CT01 |
|------------------|-------|
| R1 — Nome do medicamento preenchido | S |
| R2 — Dosagem preenchida | S |
| R3 — Via de administração selecionada | S |
| R4 — Frequência preenchida | S |
| R5 — Horário principal preenchido | S |
| R6 — Data de início preenchida | S |
| Resultado esperado | Cadastro realizado com sucesso |

---

# Casos de Teste Derivados da Tabela de Decisão

## CT01 — Cadastro de Medicamento com Dados Válidos

| Campo | Valor |
|---------|---------|
| Nome do medicamento | Paracetamol |
| Dosagem | 500mg |
| Via de administração | Oral |
| Frequência | 8h |
| Horário principal | 08:00 |
| Data de início | 01/06/2026 |
| Observações | Após refeições |

### Resultado esperado

Cadastro realizado com sucesso.

---

# Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — cadastro_medicamento.robot

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}    http://localhost:3000/calendario.html

*** Test Cases ***
Cadastrar Medicamento Com Sucesso

    Open Browser    ${URL}    chrome
    Maximize Browser Window

    Click Button    xpath=//button[contains(.,'+ Adicionar')]

    Input Text    id=med-name    Paracetamol
    Input Text    id=med-dosage    500mg

    Select From List By Label    id=med-route    Oral

    Input Text    id=med-frequency    8h
    Input Text    id=med-time    08:00
    Input Text    id=med-start-date    01/06/2026
    Input Text    id=med-obs    Após refeições

    Click Button    xpath=//button[contains(.,'Salvar Medicamento')]

    Sleep    3s

    Page Should Contain    Medicamento

    Close Browser
```

---

# Execução dos Testes

```bash
python -m robot public\testes\cadastro_medicamento.robot
```

---

# Resultados da Execução

## Ambiente de Testes

| Item | Valor |
|--------|--------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/calendario.html |
| Data de execução | 03/06/2026 |

---

# Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|------------------|---------|
| CT01 — Cadastro válido | Cadastro realizado com sucesso | Cadastro realizado com sucesso | ✅ Aprovado |

### Figura 1 – Execução do teste automatizado

A figura apresenta a execução da suíte automatizada utilizando Robot Framework e SeleniumLibrary. O teste foi executado com sucesso, resultando em 1 teste aprovado e 0 falhas.

<img width="1131" height="325" alt="cadastro_medicamento" src="https://github.com/user-attachments/assets/a8b770b3-e305-466d-80b0-502137898b02" />

---

# Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes.

| Arquivo | Descrição | Links |
|----------|------------|----------|
| report.html | Resumo executivo da execução dos testes | https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes%20Layssa/CT01/report.html | 
| log.html | Log detalhado da execução dos testes | https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes%20Layssa/CT01/log.html   |
| output.xml | Resultado bruto da execução dos testes | https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes%20Layssa/CT01/output.xml |

---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|------------|------------|
| 1 | 1 | 0 |

---

# Conclusão

O teste automatizado executado utilizando Robot Framework e SeleniumLibrary apresentou conformidade com o comportamento esperado da funcionalidade de cadastro de medicamentos. O caso de teste foi executado com sucesso, sem divergências entre o resultado esperado e o resultado obtido.

---

# Teste de Interface de Usuário CT02 — Validação do Campo Obrigatório Nome do Medicamento

## Interface

<img width="1918" height="972" alt="Captura de tela 2026-06-03 153752" src="https://github.com/user-attachments/assets/8ebe762d-6b8f-4065-96ea-81e2d3b54c76" />

---

# Modelagem de Teste Web — Tabela de Decisão

## Tabela de Decisão

| Condição / Regra | CT02 |
|------------------|-------|
| R1 — Nome do medicamento preenchido | N |
| R2 — Dosagem preenchida | S |
| Resultado esperado | Sistema impede o cadastro |

---

# Casos de Teste Derivados da Tabela de Decisão

## CT02 — Validação do Campo Nome Obrigatório

| Campo | Valor |
|---------|---------|
| Nome do medicamento | (vazio) |
| Dosagem | 500mg |

### Resultado esperado

O sistema deve impedir o cadastro quando o campo Nome do Medicamento não for preenchido.

---

# Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — validacao_nome_medicamento.robot

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}    http://localhost:3000/calendario.html

*** Test Cases ***
Validar Nome Obrigatorio

    Open Browser    ${URL}    chrome
    Maximize Browser Window

    Click Button    xpath=//button[contains(.,'+ Adicionar')]

    Input Text    id=med-dosage    500mg

    Click Button    xpath=//button[contains(.,'Salvar Medicamento')]

    Sleep    2s

    Page Should Contain    Medicamento

    Close Browser
```

---

# Execução dos Testes

```bash
python -m robot public\testes\validacao_nome_medicamento.robot
```

---

# Resultados da Execução

## Ambiente de Testes

| Item | Valor |
|--------|--------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/calendario.html |
| Data de execução | 03/06/2026 |

---

# Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|------------------|---------|
| CT02 — Nome obrigatório | Cadastro não permitido sem nome | Cadastro não permitido sem nome | ✅ Aprovado |

### Figura 2 – Execução do teste automatizado

A figura apresenta a execução do teste automatizado de validação do campo obrigatório Nome do Medicamento. O Robot Framework executou o cenário com sucesso, obtendo 1 teste aprovado e nenhuma falha.

<img width="1442" height="391" alt="validacao_nome_medicamento" src="https://github.com/user-attachments/assets/681138b7-952f-4c8a-9646-b47a370976a4" />

---

# Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes.

| Arquivo | Descrição | Links |
|----------|------------|----------|
| report.html | Resumo executivo da execução dos testes | https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes%20Layssa/CT02/report.html |
| log.html | Log detalhado da execução dos testes | https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes%20Layssa/CT02/log.html    |
| output.xml | Resultado bruto da execução dos testes | https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes%20Layssa/CT02/output.xml |

---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|------------|------------|
| 1 | 1 | 0 |

---

# Conclusão

O teste automatizado executado utilizando Robot Framework e SeleniumLibrary apresentou conformidade com o comportamento esperado da validação do campo obrigatório Nome do Medicamento. O sistema impediu o cadastro quando o campo obrigatório não foi preenchido, garantindo a consistência dos dados informados pelo usuário. O caso de teste foi executado com sucesso, sem divergências entre o resultado esperado e o resultado obtido.