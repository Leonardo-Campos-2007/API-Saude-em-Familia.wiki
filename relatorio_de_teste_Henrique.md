<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Teste – API de Cadastro</h1><h2>Informações Gerais</h2><p><strong>Projeto:</strong> API Saúde em Família</p><p><strong>Endpoint Testado:</strong> POST /cadastro</p><p><strong>Responsável:</strong> Henrique Filizola</p><p><strong>Data da Execução:</strong> 09/06/2026</p><hr><h1>CT01 – Cadastro Válido</h1><h2>Dados Enviados</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
</code></pre><h2>Resultado Esperado</h2><ul><li><p>Status Code: 201</p></li><li><p>Mensagem: "Registrado com sucesso"</p></li></ul><h2>Resultado Obtido</h2><ul><li><p>Status Code: 201</p></li><li><p>Mensagem: "Registrado com sucesso"</p></li></ul><h2>Status</h2><p>✅ APROVADO</p><h2>Evidência</h2><p>Inserir print da execução do Postman.</p><hr><h1>CT02 – Email Inválido</h1><h2>Dados Enviados</h2><pre><code class="language-json">{
  "email": "usuarioemail.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
</code></pre><h2>Resultado Esperado</h2><ul><li><p>Status Code: 400</p></li><li><p>Mensagem: "Email inválido"</p></li></ul><h2>Resultado Obtido</h2><ul><li><p>Status Code: 400</p></li><li><p>Mensagem: "Email inválido"</p></li></ul><h2>Status</h2><p>✅ APROVADO</p><h2>Evidência</h2><p>Inserir print da execução do Postman.</p><hr><h1>CT03 – Senha Inválida</h1><h2>Dados Enviados</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "11111111",
  "dataNascimento": "2000-05-10"
}
</code></pre><h2>Resultado Esperado</h2><ul><li><p>Status Code: 400</p></li><li><p>Mensagem: "Senha inválida"</p></li></ul><h2>Resultado Obtido</h2><ul><li><p>Status Code: 400</p></li><li><p>Mensagem: "Senha inválida"</p></li></ul><h2>Status</h2><p>✅ APROVADO</p><h2>Evidência</h2><p>Inserir print da execução do Postman.</p><hr><h1>CT04 – Data de Nascimento Inválida</h1><h2>Dados Enviados</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2026-15-40"
}
</code></pre><h2>Resultado Esperado</h2><ul><li><p>Status Code: 400</p></li><li><p>Mensagem: "Data de nascimento inválida"</p></li></ul><h2>Resultado Obtido</h2><ul><li><p>Status Code: 400</p></li><li><p>Mensagem: "Data de nascimento inválida"</p></li></ul><h2>Status</h2><p>✅ APROVADO</p><h2>Evidência</h2><p>Inserir print da execução do Postman.</p><hr><h1>CT05 – Idade Insuficiente</h1><h2>Dados Enviados</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2012-05-10"
}
</code></pre><h2>Resultado Esperado</h2><ul><li><p>Status Code: 400</p></li><li><p>Mensagem: "Idade insuficiente"</p></li></ul><h2>Resultado Obtido</h2><ul><li><p>Status Code: 400</p></li><li><p>Mensagem: "Idade insuficiente"</p></li></ul><h2>Status</h2><p>✅ APROVADO</p><h2>Evidência</h2><p>Inserir print da execução do Postman.</p><hr><h1>Resumo da Execução</h1>
Caso de Teste | Resultado
-- | --
CT01 | Aprovado
CT02 | Aprovado
CT03 | Aprovado
CT04 | Aprovado
CT05 | Aprovado

<h2>Resultado Final</h2><p>Total de Casos Executados: 5</p><p>Casos Aprovados: 5</p><p>Casos Reprovados: 0</p><p>Conclusão: O endpoint POST /cadastro apresentou o comportamento esperado para todos os cenários testados.</p></body></html><!--EndFragment-->
</body>
</html>