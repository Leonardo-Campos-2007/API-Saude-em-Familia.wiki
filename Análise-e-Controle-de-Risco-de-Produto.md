# Leonardo Gomes Campos:


# Henrique Filizola Salmito Ramo:
Página: Análise e Controle de Risco de Produto
 * Introdução

A análise FMEA (Failure Mode and Effects Analysis) tem como objetivo identificar possíveis modos de falha do produto, avaliando seus efeitos, causas e riscos associados.
A análise foi aplicada ao sistema LEOOSChat, considerando apenas falhas de produto, desconsiderando aspectos de processo, gestão ou operação.

Tabela FMEA
| ID | Função               | Modo de Falha              | Efeito                              | Causa                                      | S  | O  | D  | RPN | Ação                               |
|----|----------------------|----------------------------|-------------------------------------|--------------------------------------------|----|----|----|-----|------------------------------------|
| F1 | Envio de mensagem    | Mensagem não é enviada     | Falha na comunicação                | Erro na requisição ou conexão              | 9  | 6  | 5  | 270 | Teste de envio com falha de rede   |
| F2 | Recebimento          | Mensagem não aparece       | Comunicação incompleta              | Falha na atualização em tempo real         | 9  | 7  | 5  | 315 | Teste de sincronização             |
| F3 | Persistência         | Mensagem não é salva       | Perda de histórico                  | Erro no banco de dados                     | 10 | 5  | 5  | 250 | Teste de persistência              |
| F4 | Interface            | Mensagens fora de ordem    | Dificuldade de entendimento         | Erro na ordenação (timestamp)              | 7  | 6  | 6  | 252 | Teste de ordenação                 |
| F5 | Autenticação         | Falha no login/acesso      | Usuário não acessa / risco segurança| Falha na validação de credenciais          | 10 | 4  | 7  | 280 | Teste de autenticação

* Matriz FMEA (Severidade × Ocorrência)

Classificação dos riscos:

Alto risco: RPN ≥ 250
Médio risco: 150 ≤ RPN < 250
Baixo risco: RPN < 150

Distribuição dos riscos:

Alto risco:
F2 (315)
F5 (280)
F1 (270)
F4 (252)
F3 (250)
* Página: Controle de Risco
* Ações de Controle Baseadas em Teste
TF1 – Teste de envio de mensagem

Descrição: Validar envio de mensagens com e sem conexão estável
Modo de falha: F1

TF2 – Teste de recebimento em tempo real

Descrição: Verificar se mensagens aparecem imediatamente para outro usuário
Modo de falha: F2

TF3 – Teste de persistência

Descrição: Enviar mensagem e recarregar o sistema para validar armazenamento
Modo de falha: F3

TF4 – Teste de ordenação

Descrição: Validar ordem correta das mensagens no chat
Modo de falha: F4

TF5 – Teste de autenticação

Descrição: Testar login válido, inválido e acesso sem autenticação
Modo de falha: F5
