# BOTÃO DE REGISTRAR
<img width="1147" height="810" alt="{546EF9A8-55D7-48DE-8114-6D05768347CB}" src="https://github.com/user-attachments/assets/25850b4c-1c4f-4f4d-a039-93fe2751df2f" />


### Interface
<img width="401" height="207" alt="{124EA95D-C3DB-4DD9-A25F-3D5C02B8DD24}" src="https://github.com/user-attachments/assets/93c0e44a-6241-449f-96c5-3be689b61350" />


| REGRA              | CT01     | CT02         |
|--------------------|----------|--------------|
| MEDICAMENTO EXISTE | APARECE  | NÃO APARECE  |


## Casos de Teste Derivados da Tabela de Decisão
### CT01 — Medicamento resgistrado
* Se tabela prenchida = true
### Resulatado esperado:
* Botão registrar aparece

### CT02 — Medicamento não resgistrado
* Se tabela prenchida = false
### Resulatado esperado:
* Botão registrar não aparece

## Resultado dos testes

| Ferramenta        | Robot Framework                          |
|-------------------|------------------------------------------|
| Biblioteca        | SeleniumLibrary                          |
| Navegador         | Chrome                                   |
| Ambiente          | localhost                                |
| URL               | http://localhost:3000/calendario.html    |
| Data de execução  | 07/06/26                                 |

| CT    | REGRA              | RESULTADO ESPERADO | RESULTADO OBTIDO | STATUS       |
|-------|--------------------|--------------------|------------------|--------------|
| CT01  | MEDICAMENTO EXISTE | APARECE            | NÃO APARECE      | ❌ REPROVADO |
| CT02  | MEDICAMENTO EXISTE | NÃO APARECE        | APARECE          | ❌ REPROVADO |

ARQUIVOS : https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/tree/main/Testes-Leonardo

## Conclusão

Ambos os casos de teste executados nesta sessão foram **reprovados**. A página `calendario.html` não apresentou o comportamento esperado em nenhum dos cenários validados.

# TELA DE CADASTRO

### Interface

<img width="761" height="698" alt="{CCF96203-AA37-4CE9-858F-C32FF67CA5D5}" src="https://github.com/user-attachments/assets/1fe22a05-6dfe-48cc-a8f2-d5df97ce732c" />


## Tabela de Decisão

| Regra            | CT01   | CT02    |
|------------------|--------|---------|
| Campo Preenchido | Aceito | Barrado |

---

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Dados preenchidos corretamente
- Todos os campos completos

**Resultado esperado:**
- Cadastro aprovado

---

### CT02 — Campo vazio
- 1 ou mais campos vazios

**Resultado esperado:**
- Cadastro recusado

| Ferramenta        | Robot Framework                          |
|-------------------|------------------------------------------|
| Biblioteca        | SeleniumLibrary                          |
| Navegador         | Chrome                                   |
| Ambiente          | localhost                                |
| URL               | http://localhost:3000/register.html   |
| Data de execução  | 07/06/26                                 |

markdown# Relatório de Conclusão — Testes de Cadastro

## Informações Gerais

| Ferramenta       | Robot Framework                    |
|------------------|------------------------------------|
| Biblioteca       | SeleniumLibrary                    |
| Navegador        | Chrome                             |
| Ambiente         | localhost                          |
| URL              | http://localhost:3000/cadastro.html|
| Data de execução | 07/06/26                           |

---

## Tabela de Decisão

| Regra            | CT01   | CT02    |
|------------------|--------|---------|
| Campo Preenchido | Aceito | Barrado |

---

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Dados preenchidos corretamente
- Todos os campos completos

**Resultado esperado:**
- Cadastro aprovado

### CT02 — Campo vazio
- 1 ou mais campos vazios

**Resultado esperado:**
- Cadastro recusado

---

## Resultado dos Testes

| CT   | Descrição                              | Resultado Esperado | Resultado Obtido        | Status       |
|------|----------------------------------------|--------------------|-------------------------|--------------|
| CT01 | Cadastro com todos os campos preenchidos | Cadastro aprovado  | Formulário não avançou  | ❌ REPROVADO |
| CT02 | Cadastro com campos vazios              | Cadastro recusado  | Botão não foi desabilitado | ❌ REPROVADO |

---

## Consolidado

| Total de Testes | Aprovados | Reprovados | Taxa de Sucesso |
|-----------------|-----------|------------|-----------------|
| 2               | 0         | 2          | 0%              |

---

## Conclusão

Ambos os casos de teste executados foram **reprovados**. A tela de cadastro não apresentou o comportamento esperado em nenhum dos cenários validados.


