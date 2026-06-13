<html><body>
<!--StartFragment--><h3>Modelagem de Teste de Interface</h3>
<p><strong>Endpoint</strong></p>
<h2> Interface </h2>

<img width="1915" height="917" alt="interface" src="https://github.com/user-attachments/assets/08288b89-d04b-4066-ba11-7ad888dc0d11" />

<h2> Tabela de decisão</h2>

Regra | CT01 | CT02 | 
-- | -- | -- |
R1 - Nome preenchido | S | N | 
R2 - EMAIL Preenchido | S | S |
R3 - Senha preenchida | S | S |

<h2> Casos de Teste Derivados da Tabela de Decisão</h2>

<h3> CT01 - Validadação da R1 com nome normal </h3>

Campo| Valor |  
-- | -- | 
Nome|Amanda| 
Email |Amanda@gmail.com|
Senha| Senha123 |

<h4> Resultado esperado </h4>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">Cadastro Realizado com sucesso
</code></pre>


<h3> CT02 - Validadação da R1 com apenas um caractere </h3>

Campo| Valor |  
-- | -- | 
Nome|A| 
Email |Amanda@gmail.com|
Senha| Senha123 |

<h3> Resultado esperado </h3>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain"> ERR0: Coluna nome tem apenas um caractere
</code></pre>


<h2> Implementação Do teste <h2>

<h3> CT01 - Registro_sucesso.robot</h3>

<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain"># test01_registro_sucesso.robot
# Teste 01: Registro de usuário com dados válidos

*** Settings ***
Documentation     Teste de registro de usuário - Caso de Sucesso
Library           SeleniumLibrary

*** Variables ***
${URL}            http://localhost:3000/register.html
${BROWSER}        firefox

*** Test Cases ***

CT01 - Registro com dados válidos deve ser bem-sucedido
    [Documentation]    Verifica que um usuário com dados válidos consegue se cadastrar
    
    # Abrir navegador e preencher formulário
    Open Browser       ${URL}    ${BROWSER}
    Input Text         id=nome        Amanda
    Input Text         id=email       amanda@gmail.com
    Input Password     id=senha       senha123
    
    # Submeter formulário
    Click Button       css=.login-button

    
    # Fechar navegador
    Close Browser
</code></pre>

<h3> Execução de teste </h3>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">Robot registro_sucesso.robot
</code></pre>

<h3> CT02 - Registro_dados_invalidos </h3>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">*** Settings ***
Documentation     Teste de registro de usuário - Dados Inválidos
Library           SeleniumLibrary

*** Variables ***
${URL}            http://localhost:3000/register.html
${BROWSER}        chrome

*** Test Cases ***
CT02 - Registro com nome muito curto deve falhar
    [Documentation]    Verifica que nome com menos de 3 caracteres não é aceito
    
    # Abrir navegador e preencher com nome inválido
    Open Browser       ${URL}    ${BROWSER}
    Input Text         id=nome       a
    Input Text         id=email      amandajr@a.com
    Input Password     id=senha      123456
    
    # Tentar submeter
    Click Button       css=.login-button
    
    # Verificar que continua na mesma página (não cadastrou)
    Wait Until Location Is    ${URL}    2s
    
    # Verificar mensagem de erro
    Page Should Contain    Nome deve ter pelo menos 3 caracteres
    
    # Fechar navegador
    Close Browser

</code></pre>

<h3> Execução de teste </h3>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">Robot registro_dados_invalidos.robot
</code></pre>

<h2> Resultado de execução </h2>

<h3>Ambiente de testes</h3>

Item | Valor | 
-- | -- |
Ferramenta | Robot framework | 
Biblioteca | Google Chrome e Firefox |
Ambiente | localhost |
URL | http://localhost:3000/register.html | 
Data de execução | 09/062026 | 

<h3> Evidencia de caso de teste </h3>

Caso de teste | resultado esperado | Resultado Obtido | Status |
-- | -- | -- | -- |
CT01 - Validação de cadastro completo | Cadastro Feito | Cadastro Feito | Aprovado|
CT01 - validação de cadastro de um caractere | Nome com apenas um caractere | Cadastro Feito | Reprovado

<h3> Observação </h3>
<p> Enquanto CT01 apresentou o efeito esperado tanto no teste com script e Manual, o CT02 não atingiu o objetivo em nenhum dos dois</p>

<h3>Links para Scripts de ambos os testes</h3>

<h4> Link CTO1</h4>
https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/tree/main/testes_Juh/teste%201

<h4> Link CT02 </h4>
https://github.com/Leonardo-Campos-2007/API-Saude-em-Familia/tree/main/testes_Juh/teste%202

<h4> Resumo dos resultados </h4>

Total de testes| Aprovados | Reprovados | 
-- | -- | -- |
2 | 1 | 1

<h3>Conclusão</h3>
<p>CT01 apresentou como o esperado e devolveu o que foi testado, mas o CT02, não, indicado a necessidade de melhoria do sistema no quesito registro</p><!--EndFragment-->
</body>
</html>