## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
ID | 1 | 2
-- | -- | --
Playground Status | disponível | não disponível
Time Slot | disponível | não disponível
Emails | válido | válido
Tecla | Book | Book
Pós Condição | Mensagem de sucesso | Error: Campo indisponível

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Média
Localização: | Aplicativo
Objetos de Teste: | Agendamento do campo
Casos de Teste: | Testar o funcionamento para agendar um campo.
Pré-Condição: | Jogador autenticado no sistema, estar na tela de "Search"/"View Playground"
Procedimento: | 1.O jogador acessa a seção de reservas no sistema. 2.Personaliza suas escolhas, incluindo data, horário e localização desejados. 3.O sistema verifica a disponibilidade com base nas preferências do jogador. 4.Após a verificação, o jogador seleciona o campo disponível de acordo com as informações fornecidas pelo sistema. 5.O jogador confirma a reserva do campo. 6.O sistema atualiza seus registros para refletir a reserva recente.
Resultado Esperado: | Reserva do campo realizada, registros atualizados e notificação enviada ao jogador.

