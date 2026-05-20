# TESTES DE API NO POSTMAN

<img width="895" height="447" alt="{ECEED978-987E-4FEF-A6AF-0EAAD90D245F}" src="https://github.com/user-attachments/assets/e0649ddb-d7cf-433f-809c-e4c2945ab39e" />

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Eu li o documento da memória</p><h1>Documentação do Endpoint</h1><h2>Listar Usuário</h2><h3>Método</h3><pre><code class="language-http">GET
</code></pre><h3>Endpoint</h3><pre><code class="language-http">/usuarios
</code></pre><h3>URL</h3><pre><code class="language-http">http://localhost:8080/usuarios
</code></pre><h3>Descrição</h3><p>Retorna informações básicas para teste da API.</p><hr><h1>Exemplo de Requisição</h1><pre><code class="language-http">GET /usuarios
</code></pre><hr><h1>Resposta Esperada</h1><h2>Status</h2><pre><code class="language-http">200 OK
</code></pre><h2>Body</h2><pre><code class="language-json">{
    "mensagem": "API funcionando",
    "nome": "Leonardo",
    "email": "leonardo@gmail.com"
}

</code></pre><hr><h1>Campos da Resposta</h1>
Campo | Tipo | Descrição
-- | -- | --
mensagem | String | Status da API
nome | String | Nome do usuário
email | String | Email do usuário

</body></html><!--EndFragment-->
</body>
</html>
