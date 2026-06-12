<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Apresentação — Saúde em Família</h1>
<p>Este documento reúne, de forma resumida, os principais elementos do projeto <strong>Saúde em Família</strong>, seguindo o roteiro de apresentação definido pela equipe. Cada seção apresenta apenas o conteúdo selecionado como exemplo representativo.</p>
<hr>
<h2>🎯 Objetivo Geral</h2>
<p>Implementar uma solução tecnológica — o sistema <strong>Saúde em Família</strong> — com a finalidade de <strong>organizar, gerenciar, monitorar e compartilhar</strong> as informações relacionadas à administração de medicamentos entre os responsáveis pelo cuidado do paciente, promovendo maior organização e eficiência no tratamento.</p>
<hr>
<h2>🎯 Objetivos Específicos</h2>
<ol>
<li><strong>Cadastramento do paciente</strong> — desenvolver uma funcionalidade que permita armazenar informações pessoais e dados relevantes para o acompanhamento da saúde do paciente.</li>
<li><strong>Registro detalhado dos medicamentos</strong> — criar um módulo para registrar nome, dosagem, frequência, horários e orientações médicas de cada medicamento.</li>
<li><strong>Registro das administrações realizadas</strong> — desenvolver um sistema que permita aos cuidadores informar data, horário e responsável por cada administração de medicamento.</li>
</ol>
<hr>
<h2>📋 Regra de Negócio</h2>
<blockquote>
<p><strong>Falha possível:</strong> Registrar o mesmo medicamento como "tomado" mais de uma vez no mesmo horário.</p>
</blockquote>
<p><strong>Como evitar:</strong> Impedir, por regra do sistema, que existam múltiplos registros de administração para o mesmo medicamento no mesmo horário programado — bloqueando a segunda confirmação e evitando o risco de <strong>superdosagem</strong>.</p>
<hr>
<h2>👤 História de Usuário</h2>
<p><strong>Persona:</strong> <em>Maria</em>, cuidadora de seu pai <em>João</em>, que precisa tomar medicamentos diariamente. Como o cuidado é compartilhado entre os familiares, surgem problemas como esquecimento de horários, falta de comunicação entre cuidadores e risco de doses duplicadas.</p>
<p><strong>HdU1:</strong> <em>Como cuidadora, Maria quer registrar cada administração de medicamento realizada ao seu pai João, para manter um histórico atualizado, acessível a todos os cuidadores, e evitar erros como doses duplicadas.</em></p>
<hr>
<h2>⚙️ Requisito Funcional</h2>
<p><strong>RF4 — Registrar administração de medicamento com controle de horário e impedir duplicidade</strong></p>
<ul>
<li><strong>Classificação:</strong> Funcional</li>
<li><strong>Prioridade:</strong> Alta</li>
<li><strong>Referência:</strong> HdU1; RdN4</li>
</ul>
<p><strong>Descrição:</strong> O sistema deve permitir o registro da administração do medicamento pelos cuidadores, validando o horário dentro de uma janela de tolerância e impedindo múltiplos registros para o mesmo horário.</p>
<p><strong>Critério de Aceitação (Gherkin):</strong></p>
<pre><code class="language-gherkin">Cenário: Lembrete enviado no horário do medicamento
  Dado que existe um medicamento cadastrado com horário programado
  E existem cuidadores associados ao paciente
  Quando chega o horário programado do medicamento
  Então o sistema deve enviar um lembrete aos cuidadores
</code></pre>
<hr>
<h2>✅ Plano de Qualidade — Atributo: Confiabilidade (Reliability)</h2>
<p><strong>O que é:</strong> Capacidade do sistema de funcionar corretamente por longos períodos sem falhas, sem perder registros de medicação.</p>
<p><strong>Meta quantitativa:</strong></p>
<ul>
<li>Disponibilidade: <strong>99,9% de uptime mensal</strong> (máximo de 43 minutos de indisponibilidade por mês).</li>
<li>Precisão de registro: <strong>100%</strong> dos registros de medicamentos devem ser persistentes (zero perda de dados).</li>
</ul>
<p><strong>Métrica:</strong></p>
<ul>
<li><strong>Disponibilidade do sistema (Uptime):</strong> <code>(Tempo Total do Mês − Tempo de Indisponibilidade) / Tempo Total do Mês × 100</code></li>
<li><strong>Integridade dos dados:</strong> verificação da persistência correta dos registros de medicamentos no banco de dados.</li>
</ul>
<p><strong>Metodologia de Validação:</strong></p>
<ul>
<li>Monitoramento contínuo de logs para detectar falhas de registro.</li>
<li>Testes automatizados de integridade de dados realizados diariamente.</li>
<li>Backup automático a cada 6 horas.</li>
</ul>
<hr>
<h2>🛠️ FMEA</h2>
<h3>Tabela FMEA</h3>
<p>Estrutura utilizada para mapear cada modo de falha do produto:</p>

Função | Modo de Falha | Efeito | Causa | S | O | D | RPN (S×O×D) | Ação de Controle (Teste de Produto)
-- | -- | -- | -- | -- | -- | -- | -- | --
Registro de dose | F4 – Duplicidade | Superdosagem | Concorrência de usuários | 10 | 3 | 5 | 150 | Teste de Concorrência: simular múltiplos registros simultâneos para o mesmo paciente/horário.


<p><strong>Conclusão:</strong> ambos os casos de teste executados nesta sessão foram <strong>reprovados</strong>. A página <code>calendario.html</code> não apresentou o comportamento esperado em nenhum dos cenários validados.</p>
<hr></body></html><!--EndFragment-->
</body>
</html>