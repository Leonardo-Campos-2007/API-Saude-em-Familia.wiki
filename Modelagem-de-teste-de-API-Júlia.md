<html><body>
<!--StartFragment--><h3>Modelagem de Teste de API</h3>
<p><strong>Endpoint</strong></p>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">get/agenda/:id_usuario/:data</code></pre>
<h2>Partições de Equivalência — data do medicamento</h2>

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Data válida | Data com a presença de informação do medicamento do dia | informações do medicamento do dia
P2 | data invalida | data não existente | erro 

<h2> Casos de teste <h2>

<h4> CT01 - Data Valida </h4>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">{
   Id_usuario: "01",
   data: "2026-06-11"
}
</code></pre>

<h3> Resultado esperado </h3>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">Informação do medicamento cadastrado
</code></pre>

<h4> CT02 - Data invalida </h4>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">{
   Id_usuario: "01",
   data: "2026-06-46"
}
</code></pre>

<h3> Resultado esperado </h3>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">Erro no sistema
</code></pre>

<h1>documentação de API - medicamento da data </h1>

<h4>Descrição</h4>
Verificar medicamentos do dia e as informações cadastradas dele

<h4>URL</h4>
http://localhost:3000/agenda/:id_usuario/:data

<h3> CT01</H3>

<h4> Parametros</h4>

Chave | Valor |
-- | -- | 
Id_usuario | 1 | 
Data | 2026-06-11 |  

<h4> Objetivo </h4>
Verificar se as informações saem corretamente com os dados corretos

<h4>Resposta esperada:</h4>200 - OK

<h4>Resposta obtida:</h4>200 - 0K

<h4> Evidência de teste </h4>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">{
    "data": "2026-06-16",
    "medicamentos": [
        {
            "id_medicamento": 1,
            "id_usuario": 1,
            "nome": "dipirona",
            "dosagem": "25",
            "via_administracao": "Oral",
            "frequencia": "1x ao dia",
            "horario_principal": "08:00:00",
            "data_inicio": "2026-06-10T03:00:00.000Z",
            "data_termino": "2026-07-20T03:00:00.000Z",
            "observacoes": "",
            "id_administracao": null,
            "adm_status": null,
            "adm_data_hora": null,
            "adm_cuidador": null,
            "adm_observacao": null
        }
    ],
    "total": 1
}
</code></pre>

<img width="1920" height="929" alt="postman 1" src="https://github.com/user-attachments/assets/421064ed-7457-4bd0-a1f5-b4b057c2426a" />


<h3> CT02</H3>

<h4> Parametros</h4>

Chave | Valor |
-- | -- | 
Id_usuario | 1 | 
Data | 2026-06-46 |  

<h4> Objetivo </h4>
Verificar se o sistema dá erro com uma data não existente

<h4>Resposta esperada:</h4>500 - Erro interno no servidor

<h4>Resposta obtida:</h4>500 - Erro interno no servidor

<h4> Evidência de teste </h4>
<pre class="d2l-code language-plain" tabindex="0"><code class="language-plain">{
    "error": "Erro interno do servidor"
}
</code></pre>

<img width="1576" height="851" alt="postman4" src="https://github.com/user-attachments/assets/85b2cd8f-071f-41d8-9c7e-ee39e7e93c92" />

<h4> Resumo dos resultaods </h4>

Total de testes| Aprovados | Reprovados | 
-- | -- | -- |
2 | 2 | 0

<h3>Conclusão</h3>
<p>Os dois testes da API que foram executados executados apresentaram conformidade com o comportamento 
esperado do endpoint, sem divergências entre resultado obtido e 
resultado esperado.</p><!--EndFragment-->
</body>
</html>