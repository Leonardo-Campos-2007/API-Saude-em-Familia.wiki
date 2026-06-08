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

<html>
<body>
<!--StartFragment--><h2 style="font-weight: bold; font-size: 1.5em; line-height: 1; margin: 20px 0px; color: rgb(32, 33, 34); font-family: Lato, &quot;Lucida Sans Unicode&quot;, &quot;Lucida Grande&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: 0.2px; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Resultados da Execução</h2><h3 style="font-weight: bold; font-size: 1.2em; line-height: 1; margin: 19px 0px; color: rgb(32, 33, 34); font-family: Lato, &quot;Lucida Sans Unicode&quot;, &quot;Lucida Grande&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: 0.2px; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Ambiente de Testes</h3>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:3000/cadastro
Data de execução | 07/06/2026

<!--EndFragment-->
</body>
</html>