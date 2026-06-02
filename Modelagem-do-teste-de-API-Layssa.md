<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução de Testes — API de Cadastro de Medicamento</h1><h2>Endpoint</h2><p>POST /cadastroMedicamento</p><hr><h2>Documentação do Endpoint</h2><h3>Descrição</h3><p>Responsável por cadastrar medicamentos associados a um usuário.</p><h3>Base URL</h3><pre><code class="language-http">http://localhost:3000/cadastroMedicamento
</code></pre><h3>Request Body</h3><pre><code class="language-json">{
  "id_usuario": 1,
  "nome": "Paracetamol",
  "dosagem": "500mg",
  "via_administracao": "Oral",
  "frequencia": "8h",
  "horario_principal": "08:00",
  "data_inicio": "2026-06-01",
  "data_termino": "2026-06-10",
  "observacoes": "Após refeições"
}
</code></pre><h3>Respostas</h3>
Status | Descrição | Body
-- | -- | --
201 Created | Medicamento cadastrado com sucesso | { "message": "Medicamento cadastrado com sucesso" }
500 Internal Server Error | Usuário inexistente ou erro interno | { "error": "Erro interno do servidor" }

<hr><h1>Conclusão</h1><p>Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de cadastro de medicamentos. Foram validados tanto o cenário de sucesso quanto o cenário de falha para usuário inexistente, sem divergências entre os resultados esperados e os resultados obtidos.</p></body></html><!--EndFragment-->
</body>
</html>