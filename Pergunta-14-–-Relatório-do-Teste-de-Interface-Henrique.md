# Relatório de Teste de Interface – Login

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:8081 |
| Data de execução | 09/06/2026 |

---

## Resultados da Execução

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT02-01 - Login válido | Login realizado com sucesso | Login realizado com sucesso | Aprovado |
| CT02-02 - Campos obrigatórios | Email e senha obrigatórios | Email e senha obrigatórios | Aprovado |
| CT02-03 - Email inválido | Email inválido | Email inválido | Aprovado |
| CT02-04 - Usuário inexistente | Usuário não encontrado | Usuário não encontrado | Aprovado |
| CT02-05 - Senha incorreta | Senha incorreta | Senha incorreta | Aprovado |

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

---

## Evidências da Execução

### Evidência 1 – Report do Robot Framework

Inserir a imagem do arquivo report.html demonstrando:

- Total de testes: 5
- Aprovados: 5
- Reprovados: 0

### Evidência 2 – Log do Robot Framework

Inserir a imagem do arquivo log.html demonstrando a execução dos casos:

- CT02-01 – Login válido
- CT02-02 – Campos obrigatórios
- CT02-03 – Email inválido
- CT02-04 – Usuário inexistente
- CT02-05 – Senha incorreta

---

## Arquivos de Evidência

| Arquivo | Descrição |
|---|---|
| report.html | Resumo executivo da execução |
| log.html | Log detalhado da execução |
| output.xml | Resultado bruto da execução |

---

## Comando de Execução

```bash
robot testes_interface_ct02.robot