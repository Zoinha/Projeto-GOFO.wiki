## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
User Id | válido | válido
-- | -- | --
Login | válido | válido
Senha | válido | válido
Dinheiro | suficiente | insuficiente
Pós Condição | Mensagem de sucesso | ERROR: Dinheiro não é suficiente


## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Média
Localização: | Aplicativo
Objetos de Teste: | Utilização de Ewallet e pagamento de reserva
Casos de Teste: | Testar o funcionamento para pagar um campo com saldo.
Pré-Condição: | Ser registrado como jogador, possuir um saldo maior ou igual ao valor do agendamento, estar na página "Ewallet" e ter um agendamento
Procedimento: | 1.Após concluir a reserva do campo, o jogador acessa a seção de pagamento. 2.O sistema apresenta a opção de pagamento via eWallet. 3.O jogador opta por essa modalidade. 4.O sistema verifica o saldo disponível na eWallet do jogador. 5.Confirmado o saldo suficiente, o sistema calcula o valor total a ser pago ao proprietário. 6.O jogador autoriza o sistema a debitar o valor calculado de sua eWallet. 7.Em seguida, o sistema realiza a transferência do valor pago da eWallet do jogador para a do proprietário do campo.
Resultado Esperado: | Pagamento do campo realizada, registros atualizados, notificação enviada ao jogador e pagamento recebido pelo proprietário do campo.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | Agendamento do campo
Casos de Teste: | Testar o funcionamento para pagar um campo sem saldo.
Pré-Condição: | Ser registrado como jogador, não possuir um saldo maior ou igual ao valor do agendamento, estar na página "Ewallet" e ter um agendamento
Procedimento: | 1.Após concluir a reserva do campo, o jogador acessa a seção de pagamento. 2.O sistema apresenta a opção de pagamento via eWallet. 3.O jogador opta por essa modalidade. 4.O sistema verifica o saldo disponível na eWallet do jogador. 5.Sistema confirma insuficiência de saldo.
Resultado Esperado: | Jogador notificado sobre a falta de dinheiro na Ewallet, erro no agendamento.