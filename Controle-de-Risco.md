# Leonardo Gomes Campos:
# Ações de Controle Baseadas em Teste

## AC1 – Validação de Persistência
- **Descrição sucinta do teste:**  
Cadastrar uma medicação e verificar se o registro permanece salvo mesmo após atualização da página ou reinício da sessão.
- **Modo de falha controlado:**  
F1 – Perda de dados

---

## AC2 – Teste de Autenticação e Permissão
- **Descrição sucinta do teste:**  
Tentar acessar dados do paciente sem login ou com permissões insuficientes, garantindo que o acesso seja bloqueado.
- **Modo de falha controlado:**  
F2 – Acesso indevido

---

## AC3 – Teste de Envio de Lembrete
- **Descrição sucinta do teste:**  
Verificar se a notificação é enviada no horário programado com tolerância de ± 5 segundos.
- **Modo de falha controlado:**  
F3 – Atraso de notificação

---

## AC4 – Teste de Duplicidade de Registro
- **Descrição sucinta do teste:**  
Simular dois cuidadores registrando a mesma medicação simultaneamente e validar que o sistema evita duplicação.
- **Modo de falha controlado:**  
F4 – Duplicidade de registro

---

## AC5 – Teste de Validação de Entrada
- **Descrição sucinta do teste:**  
Inserir valores inválidos (ex: dosagem negativa ou texto) e verificar se o sistema impede o cadastro.
- **Modo de falha controlado:**  
F5 – Entrada inválida