# Henrique Filizola Salmito Ramos 

Página: Monitoramento: Rastreabilidade
* Requisitos (R)
R1: Usuário deve enviar mensagens
R2: Usuário deve receber mensagens em tempo real
R3: Sistema deve armazenar mensagens
R4: Sistema deve exibir mensagens corretamente
R5: Usuário deve autenticar no sistema

* Modos de Falha (F)
F1: Mensagem não enviada
F2: Mensagem não recebida
F3: Mensagem não salva
F4: Mensagens fora de ordem
F5: Falha na autenticação

*  Matriz de Rastreabilidade
| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|-------|----|----|----|----|----|----|----|----|----|----|
| T1    | A  | -  | -  | -  | -  | A  | -  | -  | -  | -  |
| T2    | -  | C  | -  | -  | -  | -  | C  | -  | -  | -  |
| T3    | -  | -  | I  | -  | -  | -  | -  | I  | -  | -  |
| T4    | -  | -  | -  | A  | -  | -  | -  | -  | A  | -  |
| T5    | -  | -  | -  | -  | A  | -  | -  | -  | -  | A  |
| TF1   | -  | -  | -  | -  | -  | P  | -  | -  | -  | -  |
| TF2   | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  |
| TF3   | -  | -  | -  | -  | -  | -  | -  | C  | -  | -  |
| TF4   | -  | -  | -  | -  | -  | -  | -  | -  | C  | -  |
| TF5   | -  | -  | -  | -  | -  | -  | -  | -  | -  | R  |

* Legenda
P: Pendente
C: Em construção
I: Implementado
A: Aprovado
R: Reprovado
-: Não se aplica 

# Leonardo Gomes Campos:
