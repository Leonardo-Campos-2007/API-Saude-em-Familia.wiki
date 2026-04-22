# Gabriel Lanius Carletto

---

## Testes de Aceite

### CT-VB-01

- **ID do Teste:** CT-VB-01
- **Tipo:** Aceite
- **Técnica:** Valor de Borda
- **Descrição:** Validar o acesso do familiar no limite máximo de tempo permitido para um convite de consentimento.
- **Pré-condição:** O paciente gerou um convite de acesso para o familiar exatamente há 23 horas e 59 minutos.
- **Entrada:** Login do familiar e tentativa de aceitar o convite no limite da expiração.
- **Passos:**
O paciente gera o link de consentimento.
Aguardar o tempo limítrofe (perto das 24h).
O familiar clica no link e realiza o login.
Tentar visualizar os dados do paciente.

- **Resultado Esperado:**O sistema deve permitir o acesso, pois o convite ainda é válido por 1 minuto.
- **Modo de Falha Relacionado:** F16.

### CT-PE-02

- **ID do Teste:** CT-PE-02
- **Tipo:** Aceite
- **Técnica:** Partição de Equivalência
- **Descrição:** Verificar a recepção e o processamento de dados de batimentos cardíacos vindos de um smartwatch.
- **Pré-condição:** Wearable integrado à API e enviando dados válidos.
- **Entrada:** Payload JSON contendo: {"bpm": 72, "timestamp": "2024-05-20T10:00:00Z"}.
- **Passos:**

Enviar o pacote de dados para o endpoint de biometria.
Consultar o dashboard de saúde do paciente.

- **Resultado Esperado:** A API processa o dado com sucesso e o valor "72 bpm" aparece no gráfico.
- **Modo de Falha Relacionado:** F17.

### CT-TD-03

- **ID do Teste:** CT-TD-03
- **Tipo:** Aceite
- **Técnica:** Tabela de Decisão
- **Descrição:** Validar a geração de log de auditoria após a alteração de uma prescrição.
- **Pré-condição:** Usuário logado com perfil de "Médico" ou "Cuidador Principal".
- **Entrada:** Alteração da dose de 500mg para 1000mg em um medicamento existente.
- **Passos:**

Editar o medicamento no painel de controle.
Salvar a alteração.
Consultar o painel de logs/auditoria.

- **Resultado Esperado:** O sistema registra a ação, o ID do usuário e os valores "de" / "para".
- **Modo de Falha Relacionado:** F20.

## Testes de Controle de Falha

### CT-PE-01

- **ID do Teste:** CT-PE-01
- **Tipo:** Controle de Falha
- **Técnica:** Partição de Equivalência
- **Descrição:** Bloquear tentativa de acesso a dados de paciente sem o consentimento prévio (BOLA).
- **Pré-condição:** Usuário autenticado tenta acessar o ID de um paciente que não faz parte de sua família.
- **Entrada:** Requisição GET para /api/v1/paciente/999 (ID de terceiro).
- **Passos:**

Disparar a requisição usando um token válido, mas sem permissão para o recurso 999.
Validar o código de status HTTP retornado.

- **Resultado Esperado:** O sistema retorna 403 Forbidden e não entrega os dados.
- **Modo de Falha Relacionado:** F16.

### CT-VB-02

- **ID do Teste:** CT-VB-02
- **Tipo:** Controle de Falha
- **Técnica:** Valor de Borda
- **Descrição:** Impedir a sobrecarga da API por excesso de requisições (Rate Limit).
- **Pré-condição:** Configuração de limite de 60 requisições por minuto por IP.
- **Entrada:** Execução de 100 requisições consecutivas em menos de 30 segundos.
- **Passos:**

Executar script de teste de carga contra o endpoint de consulta.
Analisar a resposta a partir da 61ª requisição.

- **Resultado Esperado:** O sistema retorna 429 Too Many Requests e protege os recursos do servidor.
- **Modo de Falha Relacionado:** F18.

### CT-TD-03

- **ID do Teste:** CT-TD-03
- **Tipo:** Controle de Falha
- **Técnica:** Tabela de Decisão
- **Descrição:** Garantir que dados sensíveis (CPF/Senha) não apareçam em texto claro nos logs de erro.
- **Pré-condição:** Sistema de log configurado.
- **Entrada:** Forçar um erro de validação enviando um CPF inválido e uma tentativa de login errada.
- **Passos:**

Provocar um erro 400 Bad Request na API.
Acessar o arquivo de log do servidor (error.log).
Buscar pelo payload enviado.

- **Resultado Esperado:** O sistema registra o erro, mas os campos sensíveis aparecem mascarados (ex: cpf: ***.***.***-**).
- **Modo de Falha Relacionado:** F20.