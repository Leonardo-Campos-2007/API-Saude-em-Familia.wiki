# Leonardo Gomes Campos:
<html>
<body>
<!--StartFragment--><html><head></head><body>
Ação de controle | Descrição sucinta do teste | Modo de falha controlado
-- | -- | --
AC1 – Validação de persistência | Cadastrar uma medicação e verificar se o registro permanece salvo mesmo após atualizar a página ou reiniciar a sessão. | F1 – Perda de dados
AC2 – Teste de autenticação e permissão | Tentar acessar dados do paciente sem login ou com perfil sem autorização, confirmando bloqueio do acesso. | F2 – Acesso indevido
AC3 – Teste de envio de lembrete no horário correto | Verificar se a notificação é enviada no horário programado, com tolerância máxima de ± 5 segundos. | F3 – Atraso de notificação
AC4 – Teste de duplicidade de registro | Simular dois cuidadores registrando a mesma dose ao mesmo tempo e verificar se o sistema impede duplicação. | F4 – Duplicidade de registro
AC5 – Teste de validação de entrada | Tentar cadastrar dosagem inválida, como valor negativo ou texto, e confirmar que o sistema rejeita o envio. | F5 – Entrada inválida

</body></html><!--EndFragment-->
</body>
</html>