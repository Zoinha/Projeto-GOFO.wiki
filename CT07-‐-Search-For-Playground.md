## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
ID | 1 | 2
-- | -- | --
Procura | válido | válido
Informações | Perto | Longe
Disponibilidade | Sim | não
Pós Condição | Mostrar campos perto | Nenhum campo por perto e disponível

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Média
Localização: | Aplicativo
Objetos de Teste: | Buscar por campos
Casos de Teste: | Testar o funcionamento para buscar um campo.
Pré-Condição: | Jogador ter uma conta e estar na pagina de procura
Procedimento: | 1.O jogador entra com o perfil no aplicativo. 2.Ao solicitar informações do campo, o sistema fornece informações sobre o mesmo. 3.O jogador verifica as informações fornecidas sobre o campo.
Resultado Esperado: | Campos próximos encontrados e o jogador pode fazer seu agendamento se necessário.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | Buscar por campos
Casos de Teste: | Testar o funcionamento para buscar um campo e ter erro na busca.
Pré-Condição: | Jogador ter uma conta e estar na pagina de procura
Procedimento: | 1.O jogador entra com o perfil no aplicativo. 2.Ao solicitar informações do campo, o sistema informa que não tem campos por perto.
Resultado Esperado: | Campos próximos não encontrados e o jogador não da continuidade com o processo.