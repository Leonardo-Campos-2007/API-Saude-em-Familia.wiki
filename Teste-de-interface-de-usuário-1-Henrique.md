# Teste de Interface de Usuário

## Modelagem de Teste Web – Particionamento de Equivalência

### Interface Testada

Aplicação Flask local com página inicial e tela de usuários.

URL inicial:

```txt
http://localhost:8080
```

---

## Partições Identificadas

| Funcionalidade          | Partição Válida              | Resultado Esperado                                                |
| ----------------------- | ---------------------------- | ----------------------------------------------------------------- |
| Página inicial          | Servidor disponível          | Exibe título "Servidor de Teste" e status "Servidor funcionando!" |
| Navegação para usuários | Link de usuários disponível  | Abre a tela "Usuários cadastrados"                                |
| Listagem de usuários    | Existem usuários cadastrados | Exibe "Henrique", "Joao" e total "2"                              |

---

## Casos de Teste Derivados

### CT01 – Validação da Página Inicial

| Campo           | Valor                 |
| --------------- | --------------------- |
| URL             | http://localhost:8080 |
| Título esperado | Servidor de Teste     |
| Status esperado | Servidor funcionando! |

Resultado esperado:

A página inicial deve apresentar o servidor em funcionamento.

---

### CT02 – Validação da Listagem de Usuários

| Campo              | Valor                                |
| ------------------ | ------------------------------------ |
| Ação               | Clicar em "Ver usuários cadastrados" |
| Título esperado    | Usuários cadastrados                 |
| Usuários esperados | Henrique, Joao                       |
| Total esperado     | Total de usuários: 2                 |

Resultado esperado:

A tela de usuários deve apresentar todos os usuários cadastrados.
