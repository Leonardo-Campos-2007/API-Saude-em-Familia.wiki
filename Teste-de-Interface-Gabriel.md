# BOTÃO DE REGISTRAR
<img width="1147" height="810" alt="{546EF9A8-55D7-48DE-8114-6D05768347CB}" src="https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes-gabriel/imagens-gabriel/imageregistraradministraca.png" />


### Interface
<img width="401" height="207" alt="{124EA95D-C3DB-4DD9-A25F-3D5C02B8DD24}" src="https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes-gabriel/imagens-gabriel/imageregistraradministracao.png" />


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

ARQUIVOS : hhttps://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/tree/main/Testes-Leonardo/Teste1

## Conclusão

Ambos os casos de teste executados nesta sessão foram **reprovados**. A página `calendario.html` não apresentou o comportamento esperado em nenhum dos cenários validados.

# TELA DE CADASTRO

<img width="1109" height="881" alt="{4AFB4988-81F3-4D7F-B008-6E02550ECC91}" src="https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes-gabriel/imagens-gabriel/image.png" />


### Interface

<img width="761" height="698" alt="{CCF96203-AA37-4CE9-858F-C32FF67CA5D5}" src="https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/blob/main/Testes-gabriel/imagens-gabriel/imageadicionarmedicamento.png" />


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

LINK DOS ARQUIVOS: https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/tree/main/Testes-Leonardo/Teste2

## Resultado dos Testes

| CT   | Regra              | Resultado Esperado | Resultado Obtido | Status       |
|------|--------------------|--------------------|------------------|--------------|
| CT01 | Campo Preenchido   | Cadastro aprovado  | Cadastro recusado| ❌ REPROVADO |
| CT02 | Campo Preenchido   | Cadastro recusado  | Cadastro aprovado| ❌ REPROVADO |

---

## Conclusão

Ambos os casos de teste foram **reprovados**. A página não apresentou o comportamento esperado em nenhum dos cenários validados.