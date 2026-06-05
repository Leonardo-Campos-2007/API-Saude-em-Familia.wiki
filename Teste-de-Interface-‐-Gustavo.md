---

# Modelagem de Teste de Interface de Usuário — Tela de Login

---

## Técnica: Análise de Valor Limite

---

## Tela testada:

<img width="1054" height="735" alt="image" src="https://github.com/user-attachments/assets/6dc0e03d-99bf-4287-82b7-9b56b2630f34" />

---

## Campos analisados:

| Campo | Tipo | Restrição |
|-------|------|-----------|
| Email | text (email) | Formato válido obrigatório |
| Senha | password | Preenchimento obrigatório |

---

## Limites identificados:

| Campo | Valor Limite Inferior | Valor Limite Superior |
|-------|-----------------------|-----------------------|
| Email | Formato inválido (sem @) | Formato válido (com @) |
| Senha | Vazio | Preenchido |

---

## Casos de Teste:

### CT01 — Email e senha válidos

- **Ação:** Preencher email e senha corretamente e clicar em "Entrar"
- **Entradas:**
  - Email: usuario@email.com
  - Senha: 12345678
- **Esperado:** Login realizado, redirecionamento para o calendário

---

### CT02 — Email sem @

- **Ação:** Preencher email sem @ e clicar em "Entrar"
- **Entradas:**
  - Email: usuarioemail.com
  - Senha: 12345678
- **Esperado:** Mensagem de erro de formato de email exibida pelo navegador

---

### CT03 — Email vazio

- **Ação:** Deixar o campo email vazio e clicar em "Entrar"
- **Entradas:**
  - Email: (vazio)
  - Senha: 12345678
- **Esperado:** Mensagem de campo obrigatório exibida pelo navegador

---

### CT04 — Senha vazia

- **Ação:** Preencher email e deixar senha vazia e clicar em "Entrar"
- **Entradas:**
  - Email: usuario@email.com
  - Senha: (vazio)
- **Esperado:** Mensagem de campo obrigatório exibida pelo navegador

---