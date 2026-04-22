# Gabriel Lanius Carletto

---

## Testes de Aceite

### CT-AC-01

- **ID do Teste:** CT-AC-01
- **Tipo:** Aceite
- **Técnica:** Tabela de Decisão
- **Descrição:** Validar se o familiar autorizado consegue visualizar os dados do paciente após o consentimento.
- **Pré-condição:** O paciente concedeu permissão de acesso ao familiar no sistema.
- **Entrada:** Login do familiar e acesso ao perfil do paciente vinculado.

- **Passos:**
Realizar login com a conta do familiar.
Acessar a lista de pacientes vinculados.
Selecionar o paciente que concedeu o acesso.

- **Resultado Esperado:** O sistema exibe os dados de saúde conforme o nível de permissão concedido.
- **Modo de Falha Relacionado:** F16.

### CT-AC-02

- **ID do Teste:** CT-AC-02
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

### CT-AC-03

- **ID do Teste:** CT-AC-03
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

### CT-CF-01

- **ID do Teste:** CT-CF-01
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

### CT-CF-02

- **ID do Teste:** CT-CF-02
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

### CT-CF-03

- **ID do Teste:** CT-CF-03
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