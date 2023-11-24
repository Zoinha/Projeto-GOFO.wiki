## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
Campo | válido | inválido
-- | -- | --
Campo | Disponível | indisponível
Horários | válido | inválido
Pós Condição | Horários disponíveis | Horários indisponíveis

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Baixa
Localização: | Aplicativo
Objetos de Teste: | Verificar horários no sistema
Casos de Teste: | Testar o funcionamento para verificar os horários disponíveis de um campo.
Pré-Condição: | Jogador ter uma conta e estar na pagina de pesquisa
Procedimento: | 1.O jogador entra com o perfil no aplicativo. 2.Ao solicitar informações do campo, o sistema fornece informações de horário sobre o mesmo. 3.O jogador verifica as informações fornecidas sobre o horário disponível do campo.
Resultado Esperado: | Horários verificados e possível agendamento do jogador.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | Verificar horários no sistema
Casos de Teste: | Testar o funcionamento para verificar os horários disponíveis de um campo e não ter disponibilidade.
Pré-Condição: | Jogador ter uma conta e estar na pagina de pesquisa
Procedimento: | 1.O jogador entra com o perfil no aplicativo. 2.Ao solicitar informações do campo, o sistema informa indisponibilidade de horário sobre o mesmo.
Resultado Esperado: | Indisponibilidade de horário para agendamento do campo.