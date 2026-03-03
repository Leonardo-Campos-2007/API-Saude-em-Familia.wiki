# _**Regras de Negocio**_

## Falhas que o usuário pode causar

- Colocar caracteres inválidos na barra de digitação  
- Clonar dados no banco de dados  
- Colocar horário inválido para medicação  
- Errar e-mail ou senha de login  
- Dar o medicamento no horário errado e a API constar que o medicamento foi usado corretamente  
- Informar idade negativa ou incompatível com a realidade (ex: 250 anos)  
- Registrar o mesmo medicamento como “tomado” mais de uma vez no mesmo horário  
- Excluir medicamento ainda em tratamento ativo  
- Alterar manualmente o horário para burlar o controle da medicação  
- Informar dose incorreta (ex: acima do limite diário permitido)  
- Não atualizar o estoque do medicamento após registrar o consumo  
- Inserir e-mail em formato inválido  
- Tentar acessar dados de outro usuário sem autorização  
- Interromper tratamento sem registrar justificativa  
- Cadastrar medicamentos com nomes duplicados ou grafias diferentes para o mesmo remédio  

##  Dados que não podem estar em branco no banco de dados

- Nome  
- Idade  
- Histórico de doenças crônicas  
- Medicamentos de rotina  
- E-mail  
- Senha criptografada  
- Data de início do tratamento  
- Frequência de uso do medicamento  
- Horário(s) programado(s)  
- Dosagem prescrita  
- Status do tratamento (ativo ou finalizado)  
- Identificador único do usuário (ID)  
- Identificador único do medicamento (ID)  

##  Como evitar erros

- Bloquear caso o usuário tente inserir dados inválidos  
- Impedir que dados sejam clonados  
- API avisar antecipadamente o horário do uso do medicamento  
- Implementar validação de formato (regex para e-mail, horário e senha)  
- Utilizar constraints no banco de dados (NOT NULL, UNIQUE)  
- Validar faixa etária permitida  
- Criar janela de tolerância para registro de uso do medicamento  
- Impedir múltiplos registros para o mesmo horário  
- Utilizar autenticação segura (ex: token JWT)  
- Criptografar senha antes de salvar no banco  
- Implementar controle de estoque automático  
- Criar sistema de logs para auditoria de alterações  
- Implementar bloqueio temporário após múltiplas tentativas de login inválidas  
- Validar dose máxima diária antes de registrar consumo  
- Criar alertas automáticos para reposição de medicamento  
- Implementar verificação de integridade antes de excluir dados  
- Criar confirmação dupla para ações críticas (ex: exclusão de tratamento)  