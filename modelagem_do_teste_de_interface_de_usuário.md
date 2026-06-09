<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de Interface – Tela de Cadastro de Paciente</h1><h2>Técnica Utilizada</h2><p>Particionamento de Equivalência</p><h2>Objetivo</h2><p>Validar o comportamento da tela de cadastro de paciente, garantindo que apenas dados válidos sejam aceitos pelo sistema.</p><hr><h2>Campos da Tela</h2><ul><li><p>Nome Completo</p></li><li><p>CPF</p></li><li><p>Data de Nascimento</p></li><li><p>E-mail</p></li><li><p>Telefone</p></li><li><p>Botão "Cadastrar"</p></li></ul><hr><h2>Partições de Equivalência</h2><h3>Campo Nome</h3>
Partição | Tipo
-- | --
Nome vazio | Inválida
Nome preenchido corretamente | Válida

<hr><h2>Massa de Dados</h2><h3>CT01 – Nome vazio</h3><p>Nome: ""<br>CPF: 12345678901<br>Data de Nascimento: 01/01/2000<br>E-mail: <a href="mailto:paciente@email.com">paciente@email.com</a><br>Telefone: 61999999999</p><h3>CT02 – CPF inválido</h3><p>Nome: João Silva<br>CPF: 12345<br>Data de Nascimento: 01/01/2000<br>E-mail: <a href="mailto:paciente@email.com">paciente@email.com</a><br>Telefone: 61999999999</p><h3>CT03 – CPF com letras</h3><p>Nome: João Silva<br>CPF: ABC12345678<br>Data de Nascimento: 01/01/2000<br>E-mail: <a href="mailto:paciente@email.com">paciente@email.com</a><br>Telefone: 61999999999</p><h3>CT04 – Data inválida</h3><p>Nome: João Silva<br>CPF: 12345678901<br>Data de Nascimento: 32/15/2025<br>E-mail: <a href="mailto:paciente@email.com">paciente@email.com</a><br>Telefone: 61999999999</p><h3>CT05 – E-mail inválido</h3><p>Nome: João Silva<br>CPF: 12345678901<br>Data de Nascimento: 01/01/2000<br>E-mail: pacienteemail.com<br>Telefone: 61999999999</p><h3>CT06 – Telefone vazio</h3><p>Nome: João Silva<br>CPF: 12345678901<br>Data de Nascimento: 01/01/2000<br>E-mail: <a href="mailto:paciente@email.com">paciente@email.com</a><br>Telefone: ""</p><h3>CT07 – Cadastro válido</h3><p>Nome: João Silva<br>CPF: 12345678901<br>Data de Nascimento: 01/01/2000<br>E-mail: <a href="mailto:paciente@email.com">paciente@email.com</a><br>Telefone: 61999999999</p><p>Resultado Esperado: Cadastro realizado com sucesso.</p></body></html><!--EndFragment-->
</body>
</html># Modelagem de Teste de Interface – Tela de Cadastro de Paciente

## Técnica Utilizada

Particionamento de Equivalência

## Objetivo

Validar o comportamento da tela de cadastro de paciente, garantindo que apenas dados válidos sejam aceitos pelo sistema.

---

## Campos da Tela

* Nome Completo
* CPF
* Data de Nascimento
* E-mail
* Telefone
* Botão "Cadastrar"

---

## Partições de Equivalência

### Campo Nome

| Partição                     | Tipo     |
| ---------------------------- | -------- |
| Nome vazio                   | Inválida |
| Nome preenchido corretamente | Válida   |

### Campo CPF

| Partição                    | Tipo     |
| --------------------------- | -------- |
| CPF com menos de 11 dígitos | Inválida |
| CPF com 11 dígitos          | Válida   |
| CPF contendo letras         | Inválida |

### Campo Data de Nascimento

| Partição      | Tipo     |
| ------------- | -------- |
| Data inválida | Inválida |
| Data válida   | Válida   |

### Campo E-mail

| Partição      | Tipo     |
| ------------- | -------- |
| E-mail sem @  | Inválida |
| E-mail válido | Válida   |

### Campo Telefone

| Partição                         | Tipo     |
| -------------------------------- | -------- |
| Telefone vazio                   | Inválida |
| Telefone preenchido corretamente | Válida   |

---

## Casos de Teste

| Caso de Teste | Dados de Entrada            | Resultado Esperado             |
| ------------- | --------------------------- | ------------------------------ |
| CT01          | Nome vazio                  | Sistema exibe mensagem de erro |
| CT02          | CPF com menos de 11 dígitos | Sistema exibe mensagem de erro |
| CT03          | CPF contendo letras         | Sistema exibe mensagem de erro |
| CT04          | Data de nascimento inválida | Sistema exibe mensagem de erro |
| CT05          | E-mail sem @                | Sistema exibe mensagem de erro |
| CT06          | Telefone vazio              | Sistema exibe mensagem de erro |
| CT07          | Todos os campos válidos     | Cadastro realizado com sucesso |

---

## Massa de Dados

### CT01 – Nome vazio

Nome: ""
CPF: 12345678901
Data de Nascimento: 01/01/2000
E-mail: [[paciente@email.com](mailto:paciente@email.com)](mailto:paciente@email.com)
Telefone: 61999999999

### CT02 – CPF inválido

Nome: João Silva
CPF: 12345
Data de Nascimento: 01/01/2000
E-mail: [[paciente@email.com](mailto:paciente@email.com)](mailto:paciente@email.com)
Telefone: 61999999999

### CT03 – CPF com letras

Nome: João Silva
CPF: ABC12345678
Data de Nascimento: 01/01/2000
E-mail: [[paciente@email.com](mailto:paciente@email.com)](mailto:paciente@email.com)
Telefone: 61999999999

### CT04 – Data inválida

Nome: João Silva
CPF: 12345678901
Data de Nascimento: 32/15/2025
E-mail: [[paciente@email.com](mailto:paciente@email.com)](mailto:paciente@email.com)
Telefone: 61999999999

### CT05 – E-mail inválido

Nome: João Silva
CPF: 12345678901
Data de Nascimento: 01/01/2000
E-mail: pacienteemail.com
Telefone: 61999999999

### CT06 – Telefone vazio

Nome: João Silva
CPF: 12345678901
Data de Nascimento: 01/01/2000
E-mail: [[paciente@email.com](mailto:paciente@email.com)](mailto:paciente@email.com)
Telefone: ""

### CT07 – Cadastro válido

Nome: João Silva
CPF: 12345678901
Data de Nascimento: 01/01/2000
E-mail: [[paciente@email.com](mailto:paciente@email.com)](mailto:paciente@email.com)
Telefone: 61999999999

Resultado Esperado: Cadastro realizado com sucesso.