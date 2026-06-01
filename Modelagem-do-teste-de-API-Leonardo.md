<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução de Testes — API de Validação de Usuário</h1>
<h2>Endpoint</h2>
<p><code>POST /validarLogin</code></p>
<hr>
<h2>Documentação do Endpoint</h2>
<p><strong>Descrição:</strong> Responsável por validar a entrada de usuários.</p>
<p><strong>Base URL:</strong> <code>http://localhost:3000/validarLogin</code></p>
<h3>Request Body</h3>
<pre><code class="language-json">{
  "email": "x@gmail.com",
  "senha": "XXXXXXXX"
}
</code></pre>
<h3>Respostas</h3>

Status | Descrição | Body
-- | -- | --
200 OK | Credenciais válidas | { "message": "Login realizado com sucesso", "id_usuario": 2, "nome": "Test User", "email": "testuser@example.com" }
401 Unauthorized | Email ou senha inválidos | { "message": "Email ou senha incorretos" }


<hr>
<h2>Conclusão</h2>
<p>Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.</p></body></html><!--EndFragment-->
</body>
</html>

