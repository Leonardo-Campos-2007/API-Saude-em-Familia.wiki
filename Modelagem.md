# Henrique Filizola Salmito Ramos 

## Casos de Teste

### Partição de Equivalência

**ID do Teste:** CT1  
**Tipo:** Aceite  
**Técnica:** Partição de Equivalência  

**Descrição:** Validar acesso com credenciais corretas  
**Pré-condição:** Usuário cadastrado  
**Entrada:** Usuário e senha válidos  

**Passos:**  
1. Acessar tela de login  
2. Inserir credenciais  
3. Clicar em entrar  

**Resultado Esperado:** Login realizado com sucesso  

---

**ID do Teste:** CT2  
**Tipo:** Controle de Falha  
**Técnica:** Partição de Equivalência  

**Descrição:** Validar rejeição de acesso  
**Pré-condição:** Sistema disponível  
**Entrada:** Dados inválidos  

**Passos:**  
1. Acessar login  
2. Inserir dados incorretos  
3. Tentar entrar  

**Resultado Esperado:** Acesso negado  
**Modo de Falha Relacionado:** F5  

---

### Valor de Borda

**ID do Teste:** CT3  
**Tipo:** Controle de Falha  
**Técnica:** Valor de Borda  

**Descrição:** Validar envio de mensagem vazia  
**Pré-condição:** Usuário logado  
**Entrada:** ""  

**Passos:**  
1. Abrir chat  
2. Inserir mensagem vazia  
3. Enviar  

**Resultado Esperado:** Envio bloqueado  
**Modo de Falha Relacionado:** F1  

---

**ID do Teste:** CT4  
**Tipo:** Aceite  
**Técnica:** Valor de Borda  

**Descrição:** Validar envio no limite máximo permitido  
**Pré-condição:** Usuário logado  
**Entrada:** Mensagem com tamanho máximo  

**Passos:**  
1. Abrir chat  
2. Inserir mensagem longa  
3. Enviar  

**Resultado Esperado:** Mensagem enviada com sucesso  

---

### Tabela de Decisão

| Conexão | Mensagem válida | Resultado |
|--------|----------------|----------|
| Sim | Sim | Envia |
| Sim | Não | Não envia |
| Não | Sim | Falha |
| Não | Não | Falha |

**ID do Teste:** CT5  
**Tipo:** Controle de Falha  
**Técnica:** Tabela de Decisão  

**Descrição:** Validar envio em diferentes condições  
**Pré-condição:** Usuário logado  

**Resultado Esperado:** Sistema responde corretamente conforme cenário  
**Modo de Falha Relacionado:** F1  

---

| Usuário online | Sistema ativo | Resultado |
|---------------|--------------|----------|
| Sim | Sim | Recebe |
| Sim | Não | Não recebe |
| Não | Sim | Não recebe |
| Não | Não | Não recebe |

**ID do Teste:** CT6  
**Tipo:** Aceite  
**Técnica:** Tabela de Decisão  

**Descrição:** Validar recebimento de mensagens  
**Pré-condição:** Dois usuários conectados  

**Resultado Esperado:** Mensagem recebida quando condições atendidas  