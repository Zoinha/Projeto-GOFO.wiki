## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
ID | 1 | 2
-- | -- | --
Campo | válido | válido
Agendamento | válido | válido
Pós Condição | Agendamento cancelado | Agendamento não pode ser cancelado

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Média
Localização: | Aplicativo
Objetos de Teste: | Cancelar o agendamento
Casos de Teste: | Testar o funcionamento para cancelar um agendamento.
Pré-Condição: | Jogador ter uma conta e ter um agendamento de campo
Procedimento: | 1.O jogador acessa a seção de agendamentos no sistema. 2.O sistema verifica os agendamentos com base na conta do jogador. 3.Após a verificação, o jogador seleciona o campo que quer cancelar o agendamento de acordo com as informações fornecidas pelo sistema. 4.O jogador confirma o cancelamento do campo. 5.O sistema atualiza seus registros para refletir o cancelamento recente.
Resultado Esperado: | Agendamento cancelado, registros atualizados e notificação enviada ao proprietário do campo e jogador.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | Cancelar o agendamento
Casos de Teste: | Testar o funcionamento para cancelar um agendamento e ter erro no cancelamento.
Pré-Condição: | Jogador ter uma conta e ter um agendamento de campo
Procedimento: | 1.O jogador acessa a seção de agendamentos no sistema. 2.O sistema verifica os agendamentos com base na conta do jogador. 3.Após a verificação, o jogador seleciona o campo que quer cancelar o agendamento de acordo com as informações fornecidas pelo sistema. 4.O jogador confirma o cancelamento do campo. 5.O sistema informa o jogador que não pode ser feito o cancelamento no dia agendado.
Resultado Esperado: | Jogador notificado sobre o cancelamento da solicitação, erro no cancelamento.