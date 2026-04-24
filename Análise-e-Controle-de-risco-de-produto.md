# Introdução

A análise FMEA (Failure Mode and Effects Analysis) tem como objetivo identificar possíveis modos de falha do sistema Saúde em Família, avaliando seus efeitos, causas e riscos associados. E a análise considera exclusivamente falhas do produto, desconsiderando aspectos de processo, gestão ou operação. Os modos de falha foram levantados com base nas funções críticas do sistema: registro de medicação, controle de acesso, notificação, registro de dose e entrada de dados.



## Escala utilizada
- **Severidade (S):** 1 (baixo impacto) → 10 (crítico)
- **Ocorrência (O):** 1 (raro) → 10 (frequente)
- **Detecção (D):** 1 (fácil detectar) → 10 (difícil detectar)
- **RPN:** S × O × D

---

# Matriz FMEA (Severidade × Ocorrência)

Representação dos riscos:

| Severidade \ Ocorrência | 1-2 (Baixa) | 3-4 (Média) | 5+ (Alta) |
|------------------------|------------|------------|-----------|
| **9-10 (Crítica)** | F2 | F1, F3, F4 | F5 |
| **7-8 (Alta)** | - | - | - |
| **1-6 (Baixa)** | - | - | - |

---

## Interpretação
- **F4 (Duplicidade)** → Maior risco (RPN 150) 🔴  
- **F3 (Atraso)** e **F5 (Entrada inválida)** → Alto risco 🟠  
- **F1 (Perda de dados)** → Médio-alto 🟡  
- **F2 (Segurança)** → Controlado, mas crítico ⚠️  

## Contribuintes da tabela:
* Leonardo
* Henrique
* Layssa
* Gabriel
* Gustavo da Silva Corrêa
* Júlia

---

## Prioridades de ação
1. Implementar controle de concorrência (F4)
2. Garantir precisão de notificações (F3)
3. Reforçar validação de dados (F5)
4. Melhorar resiliência de persistência (F1)
5. Manter segurança robusta (F2)


Função | Modo de Falha | Efeito | Causa | S (Severidade) | O (Ocorrência) | D (Detecção) | RPN (S×O×D) | Ação de Controle (Testes de produto)
-- | -- | -- | -- | -- | -- | -- | -- | --
Registro de medicação | F1 – Perda de dados | Histórico inconsistente | Falha no banco / API | 10 | 3 | 3 | 90 | Teste de Volume e Persistência: Validar integridade dos dados após quedas simuladas de conexão.
Controle de acesso | F2 – Acesso indevido | Vazamento de dados | Falha de autenticação | 10 | 2 | 2 | 40 | Particionamento de Equivalência: Testar acessos com diferentes perfis (Admin, Médico, Paciente, Visitante).
Notificação | F3 – Atraso de notificação | Medicação fora do horário | Problema em fila/serviço | 9 | 4 | 4 | 144 | Tabela de Decisão: Validar disparo de alertas considerando diferentes fusos horários e estados da fila.
Registro de dose | F4 – Duplicidade | Superdosagem | Concorrência de usuários | 10 | 3 | 5 | 150 | Teste de Concorrência: Simular múltiplos registros simultâneos para o mesmo paciente/horário.
Entrada de dados | F5 – Entrada inválida | Dose incorreta | Falta de validação | 9 | 5 | 3 | 135 | BVA e EP: Testar limites (0.1mg, 500mg) e partições de valores (negativos, letras, símbolos).
Notificação | F6 – O alarme dispara no horário correspondente a outro medicamento. | Dose incorreta (risco de ingestão do remédio errado) | Erro de indexação no banco de dados local ou falha no scheduler. | 10 | 3 | 6 | 180 | Teste de Transição de Estado e Casos de Uso: Criar cronogramas densos e validar se o ID do alerta bate com o ID do remédio no disparo.
Interface de Usuário | F7 – Baixo contraste de cores e fonte pequena. | Omissão ou troca de medicação por dificuldade de leitura. | UI não segue as diretrizes de acessibilidade (WCAG) para idosos. | 8 | 7 | 2 | 112 | Testes de Usabilidade e Acessibilidade: Uso de ferramentas de análise de contraste e testes com usuários reais da terceira idade.
Cadastro de Receita | F8 – Ausência de alerta sobre interações medicamentosas perigosas. | Intoxicação ou anulação do efeito dos remédios. | Banco de dados farmacológico desatualizado ou falha na API. | 10 | 4 | 8 | 320 | Teste de Integração e Tabela de Decisão: Validar o cruzamento de remédios incompatíveis, forçando o sistema a emitir alertas críticos.
Sincronização | F9 – Perda de dados offline (confirmação não sobe para a nuvem). | Falso alerta para o cuidador, gerando pânico ou dupla dosagem. | Ausência de cache local adequado ou falha na rotina de reconexão. | 8 | 6 | 4 | 192 | Teste de Interrupção de Rede (Chaos Engineering): Alternar entre Wi-Fi, 4G e Modo Avião durante a confirmação e verificar o handshake.
Execução do Sistema | F10 – Incompatibilidade com versões antigas do Android/iOS. | Aplicativo fecha sozinho (crash) ou não instala. | Uso de bibliotecas recentes incompatíveis com celulares antigos. | 6 | 8 | 2 | 96 | Teste de Compatibilidade e Fragmentação: Rodar automações em Device Farms, focando em sistemas operacionais com 4 a 6 anos de defasagem.
Backup de dados | F11 – Backup não executado corretamente | Perda total do histórico do paciente | Falha na rotina automática de backup | 10 | 3 | 7 | 210 | Teste de Recuperação: Simular falhas e validar restauração completa dos dados a partir do backup.
Autenticação | F12 – Sessão expira incorretamente | Usuário impedido de acessar o sistema | Erro no gerenciamento de sessão/token | 6 | 5 | 4 | 120 | Teste de Sessão: Validar tempo de expiração e renovação de token em diferentes cenários.
Relatórios | F13 – Geração de relatório incorreta | Informações inconsistentes para médicos/cuidadores | Erro na lógica de agregação de dados | 7 | 4 | 5 | 140 | Teste Funcional: Validar relatórios com diferentes conjuntos de dados e comparar com resultados esperados.
Integração com cuidador | F14 – Falha no envio de alertas para cuidadores | Falta de intervenção em caso de erro de medicação | Problema em serviço de envio (push/SMS) | 9 | 4 | 6 | 216 | Teste de Integração: Simular falhas no serviço de envio e validar mecanismos de retry.
Controle de horário | F15 – Erro ao considerar fuso horário/horário de verão | Medicamento tomado em horário incorreto | Falha na conversão de horário do sistema | 9 | 3 | 6 | 162 | Teste de Data/Hora: Simular diferentes fusos e mudanças de horário de verão para validar consistência dos alertas.
Gestão de Consentimento | F16 – Compartilhamento de dados sem autorização | Violação de privacidade e penalidades legais (LGPD) | Falha na lógica de verificação de permissões entre membros da família | 10 | 2 | 5 | 100 | Teste de Autorização (BOLA/BFLA): Validar se um membro da família consegue acessar dados de outro sem o "opt-in" explícito.
Integração com Wearables | F17 – Ingestão de dados biométricos corrompidos | Gráficos de saúde errôneos e diagnósticos falsos | Falha no parse de JSON ou falta de sanitização de dados de terceiros | 8 | 5 | 4 | 160 | Fuzz Testing: Enviar pacotes de dados malformados ou com valores extremos para a API de ingestão e validar o tratamento de erros.
Disponibilidade da API | F18 – Esgotamento de recursos (DDoS/Spike) | Sistema indisponível em momentos de emergência | Falha na implementação de Rate Limiting ou Throttling | 9 | 4 | 3 | 108 | Teste de Carga e Stress: Simular picos de acessos simultâneos para identificar o ponto de ruptura e validar políticas de limites de requisições.
Histórico Clínico | F19 – Inconsistência de cache (Race Condition) | O cuidador vê uma informação desatualizada sobre uma dose já tomada | Falha na invalidação de cache distribuído (Redis/CDN) | 9 | 3 | 7 | 189 |Teste de Concorrência e Cache: Realizar leituras e escritas rápidas e verificar se a API retorna o dado mais recente (Strict Consistency).
Auditoria de Dados | F20 – Log de eventos incompleto ou exposto | Impossibilidade de rastrear quem alterou uma prescrição | Logs não capturam o ID do autor ou são salvos em texto claro | 7 | 4 | 5 | 140 |Security Auditing: Verificar se todos os endpoints de escrita (POST/PUT/DELETE) geram logs imutáveis e se dados sensíveis estão mascarados nos logs.
| Agendamento de medicação  | F21 – Conflito de horários entre medicamentos           | Confusão no tratamento e risco de erro na administração     | Falta de validação de sobreposição de horários          | 9 | 4 | 5 | 180 | Teste de Tabela de Decisão: Validar cenários com horários conflitantes e verificar se o sistema alerta ou impede o cadastro |
| Edição de medicação       | F22 – Alteração não refletida no sistema                | Usuário segue instrução desatualizada                       | Falha na atualização de estado ou cache                 | 8 | 5 | 6 | 240 | Teste de Atualização de Estado: Editar medicação e validar propagação da alteração em todas as telas e dispositivos |
| Exclusão de medicação     | F23 – Exclusão parcial de dados                         | Resíduos de dados causam inconsistência no sistema          | Falha na remoção em cascata no banco de dados           | 8 | 4 | 6 | 192 | Teste de Exclusão: Remover medicação e verificar se todos os dados relacionados foram corretamente apagados |
| Histórico de notificações | F24 – Notificações não registradas no histórico         | Perda de rastreabilidade das ações do sistema               | Falha no log ou armazenamento de eventos                | 7 | 5 | 5 | 175 | Teste de Registro de Eventos: Disparar notificações e validar se todas são registradas corretamente no histórico |
| Configuração do usuário   | F25 – Preferências não salvas corretamente              | Configurações do usuário são perdidas                       | Falha na persistência local ou sincronização            | 6 | 6 | 5 | 180 | Teste de Persistência: Alterar configurações e validar manutenção após logout, reinício do app e troca de dispositivo |
| Cadastro de paciente | F26 – Cadastro de paciente aceito sem nenhum cuidador associado | Paciente fica sem responsável; nenhum lembrete é enviado | Ausência de regra de negócio exigindo ao menos um cuidador no cadastro | 8 | 5 | 4 | 160 | Teste Funcional: Tentar cadastrar paciente sem associar cuidador e validar que o sistema rejeita com erro descritivo. |
| Cadastro de cuidador | F27 – E-mail do cuidador aceito com formato inválido | Notificações nunca chegam ao destinatário; cuidador inacessível pelo sistema | Ausência de validação de formato de e-mail no backend | 6 | 5 | 3 | 90 | Teste de Particionamento de Equivalência: Enviar e-mails com formatos inválidos (sem @, sem domínio, com espaços) e validar rejeição HTTP 400. |
| Cadastro de medicamento | F28 – Horário de administração aceito com formato inválido (ex.: 25:00 ou texto livre) | Agendador não consegue programar lembrete; medicamento sem notificação | Ausência de validação de formato HH:MM no backend | 7 | 5 | 3 | 105 | Teste de Valor Limite: Enviar horários no limite (00:00, 23:59) e fora do limite (24:00, -01:00, texto) e validar comportamento da API. |
| Registro de administração | F29 – Registro de administração aceito fora da janela de tolerância do horário programado | Histórico impreciso; relatórios de adesão ao tratamento incorretos | Ausência de validação de janela de tolerância no endpoint de registro | 7 | 4 | 5 | 140 | Teste de Tabela de Decisão: Registrar administrações dentro e fora da janela de tolerância e validar quais são aceitas ou rejeitadas. |
| Associação cuidador-paciente | F30 – Remoção do único cuidador associado a um paciente aceita sem bloqueio | Paciente fica sem responsável; nenhum lembrete é enviado a partir da remoção | Ausência de validação de mínimo de cuidadores antes de executar a remoção | 8 | 3 | 4 | 96 | Teste Funcional: Tentar remover o único cuidador de um paciente e validar que o sistema bloqueia a operação com HTTP 422. | 
Registro de dose | F31 – Registrar confirmação mesmo sem interação do usuário | Histórico de adesão fraudulento; cuidador não intervém quando necessário | Falha na lógica de detecção de clique real contra evento fantasma | 9 | 3 | 5 | 135 | Teste de Interface: Simular eventos de toque acidentais, sobreposição de elementos e comandos de leitor de tela que disparem confirmação sem intenção. | 
Registro de dose | F32 – Não impedir o registro de medicamento já tomado no mesmo horário | Dupla dosagem | Ausência de validação de estado "já confirmado" no momento do segundo registro | 10 | 4 | 4 | 160 | Teste de Carga e Limite: Gerar relatórios para semanas com muitos registros e validar integridade e formato em diferentes tamanhos de tela e leitores de PDF. | 
Relatórios | F33 – Não exportar relatório semanal completo para o médico | Médico toma decisão sem dados confiáveis; comprometimento do tratamento | Falha na geração ou formatação do PDF/CSV | 8 | 4 | 5 | 160 | Teste de Carga e Limite: Gerar relatórios para semanas com muitos registros e validar integridade e formato em diferentes tamanhos de tela e leitores de PDF. | 
Cadastro de medicamento | F34 – Permitir que o idoso tome medicamento já vencido sem alerta | Ineficácia do tratamento ou toxicidade por degradação do fármaco | Falha na validação de data de validade no momento do registro da dose ou ausência de alerta visual no agendamento | 10 | 5 | 6 | 300 | Teste de Regras de Negócio: Cadastrar medicamento com validade vencida, tentar registrar dose e validar que o sistema bloqueia ou emite alerta crítico confirmável. | 
Execução do Sistema | F35 – Descarga total da bateria suprimir todos os alarmes sem alerta prévio | Paciente perde múltiplas doses sequenciais sem saber | Ausência de monitoramento de nível de bateria e alerta preditivo antes do desligamento | 9 | 6 | 7 | 378 | Teste de Condição de Limite de Hardware (Mock): Simular nível de bateria crítico e validar que o sistema emite alerta sonoro e visual específico e agenda verificação pós-carga. |





teste