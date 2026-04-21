# # Leonardo:

# Casos de Teste – Técnicas de Projeto

---

# ✅ Partição de Equivalência

## 🧪 CT-PE-01
* **ID do Teste:** CT-PE-01  
* **Tipo:** Controle de Falha  
* **Técnica:** Partição de Equivalência  

### Descrição
Validar se a notificação exibe o medicamento correto quando há múltiplos agendamentos em horários próximos.

### Pré-condição
Existem medicamentos cadastrados com horários próximos.

### Entrada
- Medicamento A (ID: 1) → 08:00  
- Medicamento B (ID: 2) → 08:01  

### Passos
1. Agendar dois medicamentos com horários próximos  
2. Aguardar o disparo das notificações  
3. Verificar o nome exibido em cada notificação  

### Resultado Esperado
Cada notificação deve exibir corretamente o nome correspondente ao ID do medicamento agendado.

- **Modo de Falha Relacionado:** F6  

---

## 🧪 CT-PE-02
* **ID do Teste:** CT-PE-02  
* **Tipo:** Controle de Falha  
* **Técnica:** Partição de Equivalência  

### Descrição
Validar o comportamento do sistema ao cadastrar combinações de medicamentos com diferentes níveis de risco.

### Pré-condição
Base de dados contém interações medicamentosas cadastradas.

### Entrada
- Combinação segura  
- Combinação perigosa  
- Combinação desconhecida  

### Passos
1. Cadastrar uma combinação segura  
2. Cadastrar uma combinação perigosa  
3. Cadastrar uma combinação desconhecida  

### Resultado Esperado
- Combinação segura → permitida  
- Combinação perigosa → bloqueada ou com alerta crítico  
- Combinação desconhecida → permitida sem alerta  

- **Modo de Falha Relacionado:** F8  

---

# 🔹 Análise de Valor de Borda

## 🔎 CT-BV-01
* **ID do Teste:** CT-BV-01  
* **Tipo:** Controle de Falha  
* **Técnica:** Valor de Borda  

### Descrição
Validar o comportamento da interface com tamanhos extremos de fonte do sistema.

### Pré-condição
Aplicativo instalado e funcional.

### Entrada
- Fonte mínima do sistema  
- Fonte máxima do sistema  

### Passos
1. Configurar fonte no tamanho mínimo  
2. Abrir o aplicativo e avaliar legibilidade  
3. Configurar fonte no tamanho máximo  
4. Avaliar layout e possíveis quebras  

### Resultado Esperado
A interface deve permanecer legível e funcional, sem quebras de layout, em ambos os extremos.

- **Modo de Falha Relacionado:** F7  

---

## 🔎 CT-BV-02
* **ID do Teste:** CT-BV-02  
* **Tipo:** Controle de Falha  
* **Técnica:** Valor de Borda  

### Descrição
Validar a sincronização de dados em condições limite de conectividade.

### Pré-condição
Usuário autenticado no sistema.

### Entrada
- Sem conexão com a internet  
- Conexão restaurada imediatamente após registro  

### Passos
1. Desativar a internet  
2. Registrar uma dose de medicamento  
3. Reativar a internet rapidamente  
4. Verificar sincronização dos dados  

### Resultado Esperado
Os dados devem ser armazenados localmente e sincronizados corretamente após a reconexão.

- **Modo de Falha Relacionado:** F9  

---

# 🔹 Tabela de Decisão

## 📊 CT-TD-01
* **ID do Teste:** CT-TD-01  
* **Tipo:** Controle de Falha  
* **Técnica:** Tabela de Decisão  

### Descrição
Validar o comportamento do sistema em diferentes condições de conectividade.

### Pré-condição
Sistema com suporte a funcionamento offline.

### Entrada

| Internet        | Ação do usuário | Resultado esperado |
|----------------|---------------|------------------|
| Ativa          | Registrar dose | Salva e sincroniza |
| Inativa        | Registrar dose | Salva localmente |
| Inativa → Ativa| Reconectar     | Sincroniza dados |

### Passos
1. Executar cada cenário da tabela  
2. Observar o comportamento do sistema  
3. Validar a persistência e sincronização  

### Resultado Esperado
O sistema deve cumprir corretamente cada regra definida para os cenários apresentados.

- **Modo de Falha Relacionado:** F9  

---

## 📊 CT-TD-02
* **ID do Teste:** CT-TD-02  
* **Tipo:** Controle de Falha  
* **Técnica:** Tabela de Decisão  

### Descrição
Validar a compatibilidade do sistema com diferentes versões de sistema operacional.

### Pré-condição
Ambientes de teste disponíveis (emuladores ou dispositivos físicos).

### Entrada

| Versão do SO   | Instalação     | Execução        |
|---------------|--------------|----------------|
| Atual         | OK           | OK             |
| Antiga        | OK           | OK             |
| Muito antiga  | Falha esperada | Não executa   |

### Passos
1. Instalar o aplicativo em versão atual  
2. Instalar em versão antiga suportada  
3. Testar execução das funcionalidades críticas  

### Resultado Esperado
O aplicativo deve funcionar corretamente nas versões suportadas e falhar de forma controlada nas não suportadas.

- **Modo de Falha Relacionado:** F10  

---