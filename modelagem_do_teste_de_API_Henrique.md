<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API – POST /cadastro</h1><h2>Técnica Utilizada</h2><p>Particionamento de Equivalência</p><h2>Objetivo</h2><p>Validar o comportamento do endpoint de cadastro para entradas válidas e inválidas.</p><h2>Endpoint Testado</h2><p>POST /cadastro</p><hr><h2>Identificação das Partições</h2>
Partição | Descrição | Tipo
-- | -- | --
P1 | Email sem @ | Inválida
P2 | Senha igual a 11111111 | Inválida
P3 | Data de nascimento inválida | Inválida
P4 | Usuário menor de 18 anos | Inválida
P5 | Dados válidos | Válida

<hr><h2>Massa de Dados</h2><h3>CT01 – Email inválido</h3><pre><code class="language-json">{
  "email": "usuarioemail.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
</code></pre><h3>CT02 – Senha inválida</h3><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "11111111",
  "dataNascimento": "2000-05-10"
}
</code></pre><h3>CT03 – Data inválida</h3><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2026-15-40"
}
</code></pre><h3>CT04 – Menor de idade</h3><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2012-05-10"
}
</code></pre><h3>CT05 – Cadastro válido</h3><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>