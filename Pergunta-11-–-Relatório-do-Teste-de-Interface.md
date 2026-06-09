
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/76dbfab5-c68e-4a6f-956b-3f0dcc58ce22" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/850a422d-2bb2-495a-863f-17ffb4e49d5b" />


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Teste de Interface</h1><h2>Ambiente de Testes</h2>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:8080
Data de execução | 09/06/2026

<hr><h2>Comando de Execução Utilizado</h2><pre><code class="language-bash">robot testes_interface.robot
</code></pre><hr><h2>Conclusão</h2><p>Os testes automatizados verificaram com sucesso a página inicial da aplicação e a funcionalidade de listagem de usuários utilizando Robot Framework e SeleniumLibrary.</p><p>Todos os cenários executados apresentaram os resultados esperados, sem falhas identificadas.</p></body></html><!--EndFragment-->
</body>
</html># Relatório de Teste de Interface

## Ambiente de Testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Robot Framework       |
| Biblioteca       | SeleniumLibrary       |
| Navegador        | Google Chrome         |
| Ambiente         | Localhost             |
| URL              | http://localhost:8080/ |
| Data de execução | 09/06/2026            |

---

## Resultados da Execução

| Caso de Teste               | Resultado Esperado                     | Resultado Obtido                       | Status   |
| --------------------------- | -------------------------------------- | -------------------------------------- | -------- |
| CT01 - Página inicial       | Título e status exibidos corretamente  | Título e status exibidos corretamente  | Aprovado |
| CT02 - Usuários cadastrados | Usuários e total exibidos corretamente | Usuários e total exibidos corretamente | Aprovado |

---

## Evidência da Execução

Inserir aqui a imagem gerada pelo Robot Framework (log.html), mostrando:

* Total de testes: 2
* Aprovados: 2
* Reprovados: 0

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte:

| Arquivo     | Descrição                    |
| ----------- | ---------------------------- |
| report.html | Resumo executivo da execução |
| log.html    | Log detalhado da execução    |
| output.xml  | Resultado bruto da execução  |

---

## Comando de Execução Utilizado

```bash
robot testes_interface.robot
```

---

## Conclusão

Os testes automatizados verificaram com sucesso a página inicial da aplicação e a funcionalidade de listagem de usuários utilizando Robot Framework e SeleniumLibrary.

Todos os cenários executados apresentaram os resultados esperados, sem falhas identificadas.