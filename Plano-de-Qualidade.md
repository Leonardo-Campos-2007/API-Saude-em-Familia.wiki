
# Plano de Qualidade


##  Identificação dos atributos relevantes para o projeto
**1. Confiabilidade (Reliability)**

O que é:
Capacidade do sistema funcionar corretamente por longos períodos sem falhas.

Por que é importante na API:

* O sistema não pode perder registros de medicamentos tomados.

* A API precisa registrar corretamente o histórico de uso.

* Falhas podem levar a erros graves no controle da medicação.

**2. Segurança (Security)**

O que é:
Proteção dos dados contra acesso não autorizado.

Por que é importante:

* Dados médicos são informações sensíveis.

* Apenas o usuário ou profissionais autorizados devem acessar os dados.

**3. Usabilidade (Usability)**

O que é:
Facilidade de uso do sistema.

* Por que é importante:

 * Muitos usuários podem ser idosos ou pessoas com dificuldades tecnológicas.

* A API deve facilitar integração com aplicativos simples.

**4.  Manutenibilidade (Maintainability)**

O que é:
Facilidade de modificar e atualizar o sistema.

Por que é importante:

* Novas regras médicas podem surgir.

* Pode ser necessário adicionar novos tipos de medicamentos ou tratamentos.

## Definição de metas quantitativas e critérios mensuráveis para cada atributo.
 
**1. Confiabilidade (Reliability)**

Metas quantitativas:
   
 *  Disponibilidade: 99.9% de uptime mensal (máximo de 43 minutos de indisponibilidade por mês.
 *  Taxa de sucesso: 99.5% das requisições devem ser completadas com sucesso.
 *  Precisão de registro: 100% dos registros de medicamentos devem ser persistentes (zero perda de dados).

Critérios mensuráveis:

 *  Monitoramento contínuo de logs para detectar falhas de registro.
 *  Testes automatizados de integridade de dados diariamente.
 *  Backup automático a cada 6 horas;

**2. Segurança (Security)**

Metas quantitativas:

 *  Autenticação: 100% das requisições à API devem ser autenticadas.
 *  Criptografia: 100% do tráfego deve utilizar HTTPS/TLS 1.3.
 *  Taxa de bloqueio: 100% das tentativas de acesso não autorizado devem ser bloqueadas.

Critérios mensuráveis:

 *  Testes de penetração trimestrais com 0 vulnerabilidades críticas.
 *  Logs de auditoria para todas as operações com dados sensíveis.

**3. Usabilidade (Usability)**

Metas quantitativas:

 *  Tempo de resposta: 95% das requisições devem responder em ≤ 300ms.
 *  Taxa de erros amigáveis: 100% das mensagens de erro devem ser claras e acionáveis.

Critérios mensuráveis:

 *  Testes com usuários reais atingindo ≥ 90% de sucesso na primeira tentativa.
 *  Documentação com exemplos práticos para todos os endpoints.

**4. Manutenibilidade (Maintainability)**

Metas quantitativas:

 *  Cobertura de testes: ≥ 85% de cobertura de código.
 *  Complexidade ciclomática: ≤ 10 por função/método.

Critérios mensuráveis:

 *  Documentação de arquitetura atualizada a cada sprint.
 *  Zero warnings em linters e code analysis.


## Descrição das métricas utilizadas.

## Ferramentas ou procedimentos de medição.

## Métodos de medição e validação no mundo profissional

Adequação Funcional

Refere-se à capacidade do sistema de realizar corretamente suas funções.

No sistema Saúde em Família, isso inclui:

Cadastro de pacientes

Cadastro de medicamentos

Registro de horários e doses

Histórico de administração de medicamentos

Medição:
Em um projeto real seriam realizados testes funcionais e testes de aceitação para verificar se todas as funcionalidades funcionam corretamente.

Confiabilidade

A confiabilidade garante que o sistema funcione corretamente e sem falhas.

Medição:
Em um ambiente profissional poderiam ser feitos testes de estabilidade e monitoramento de erros para verificar se o sistema funciona de forma consistente.

Usabilidade

A usabilidade está relacionada à facilidade de uso do sistema.

Como o sistema será utilizado por familiares e cuidadores, a interface precisa ser simples e intuitiva.

Medição:
Em um cenário real poderiam ser feitos testes com usuários, analisando se eles conseguem utilizar o sistema facilmente.

Eficiência de Desempenho

Refere-se ao tempo de resposta do sistema e ao uso de recursos.

Medição:
Em projetos profissionais poderiam ser realizados testes de desempenho e testes de carga, simulando vários usuários acessando o sistema ao mesmo tempo.

Segurança

A segurança garante que as informações do sistema sejam protegidas contra acessos indevidos.

Medição:
Em um ambiente profissional poderiam ser utilizados testes de segurança e análise de vulnerabilidades para identificar possíveis falhas.