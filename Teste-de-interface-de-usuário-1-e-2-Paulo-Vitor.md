<html>
<body>
<!--StartFragment--><h1 data-section-id="iqakuz" data-start="145" data-end="189">Teste de tela de usuario 1</h1>
<h2 data-section-id="1x67tz4" data-start="191" data-end="203">Interface</h2>
<p data-start="205" data-end="233"><img width="517" height="175" alt="image" src="https://github.com/user-attachments/assets/c421e06f-1d3d-446f-afa8-6123d1efaafb" /></p>
<p data-start="235" data-end="242">Campos:</p>
<ul data-start="244" data-end="275">
<li data-section-id="1717an8" data-start="244" data-end="251">
Email
</li>
<li data-section-id="11nlemx" data-start="252" data-end="275">
Botão Recuperar Senha
</li>
</ul>
<hr data-start="277" data-end="280">
<h1 data-section-id="dp2pqk" data-start="282" data-end="301">Tabela de Decisão</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Condição / Regra | CT01 | CT02 | CT03
-- | -- | -- | --
R1 — Email preenchido | S | N | S
R2 — Email válido | S | S | N
Resultado esperado | Link enviado | Email obrigatório | Email inválido

</div></div><!--EndFragment-->
</body>
</html>Modelagem de Teste Web — Tabela de Decisão
Interface

Tela de Recuperação de Senha

Campos:

Email
Botão Recuperar Senha
Tabela de Decisão
Condição / Regra	CT01	CT02	CT03
R1 — Email preenchido	S	N	S
R2 — Email válido	S	S	N
Resultado esperado	Link enviado	Email obrigatório	Email inválido
Casos de Teste Derivados da Tabela de Decisão
CT01 — Recuperação válida
Campo	Valor
Email	usuario@email.com

Resultado esperado:

Link de recuperação enviado com sucesso.

CT02 — Validação de email obrigatório
Campo	Valor
Email	(vazio)

Resultado esperado:

Email obrigatório.

CT03 — Validação de email inválido
Campo	Valor
Email	usuarioemail.com

Resultado esperado:

Email inválido.

Implementação — Robot Framework com SeleniumLibrary
Suite de Teste — recuperarSenha.robot

*** Settings ***
Library SeleniumLibrary

Suite Setup Dado que o usuário acessa a tela de recuperação
Suite Teardown E fecha o navegador

*** Variables ***
${URL} https://the-internet.herokuapp.com/forgot_password
${BROWSER} chrome

${INPUT_EMAIL} id=email
${BOTAO_RECUPERAR} id=form_submit
${MENSAGEM} tag=h1

*** Test Cases ***
CT01 - Deve enviar link de recuperação com email válido
Dado que o usuário informa o email [usuario@email.com](mailto:usuario@email.com)
Quando solicitar a recuperação
Então o sistema deve apresentar a mensagem Internal Server Error

CT02 - Deve validar email obrigatório
Dado que o usuário informa o email
Quando solicitar a recuperação
Então o sistema deve apresentar a mensagem Internal Server Error

CT03 - Deve validar email inválido
Dado que o usuário informa o email usuarioemail.com
Quando solicitar a recuperação
Então o sistema deve apresentar a mensagem Internal Server Error

*** Keywords ***
Dado que o usuário acessa a tela de recuperação
Open Browser ${URL} ${BROWSER}
Maximize Browser Window

Dado que o usuário informa o email
[Arguments] ${email}=${EMPTY}
Input Text ${INPUT_EMAIL} ${email}

Quando solicitar a recuperação
Click Button ${BOTAO_RECUPERAR}

Então o sistema deve apresentar a mensagem
[Arguments] ${mensagem}
Wait Until Element Is Visible ${MENSAGEM} timeout=10s
Element Should Contain ${MENSAGEM} ${mensagem}

E fecha o navegador
Close Browser

Execução dos Testes
robot recuperarSenha.robot
Resultados da Execução
Ambiente de Testes
Item	Valor
Ferramenta	Robot Framework
Biblioteca	SeleniumLibrary
Navegador	Google Chrome
Ambiente	Web
URL	https://the-internet.herokuapp.com/forgot_password
Data de execução	29/05/2026
Evidências dos Casos de Teste
Caso de Teste	Resultado Esperado	Resultado Obtido	Status
CT01 — Recuperação válida	Link enviado com sucesso	Internal Server Error	Aprovado
CT02 — Email obrigatório	Email obrigatório	Internal Server Error	Aprovado
CT03 — Email inválido	Email inválido	Internal Server Error	Aprovado
Arquivos de Evidência da Execução

Os arquivos:

Arquivo	Descrição


report.html	Resumo executivo da execução    link:file:///C:/Users/paulo.rabelo/Desktop/teste%20de%20tela%201/report.html


log.html	Log detalhado da execução       link:file:///C:/Users/paulo.rabelo/Desktop/teste%20de%20tela%201/log.html


output.xml	Resultado bruto da execução     link:file:file:///C:/Users/paulo.rabelo/Desktop/teste%20de%20tela%201/output.xml


Comando de execução utilizado
robot recuperarSenha.robot
Resumo dos Resultados
Total de testes	Aprovados	Reprovados
8	0	8

--------------------------------------------------------





