## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
ID | 1 | 2
-- | -- | --
User ID | válido | inválido
Relatório | válido | inválido
Pós Condição | Relatório enviado | Relatório não enviado

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Média
Localização: | Aplicativo
Objetos de Teste: | Criação de relatório
Casos de Teste: | Testar o funcionamento para criar um relatório.
Pré-Condição: | Jogador ter uma conta e solicitar a criação de um relatório
Procedimento: | 1.Navega até a seção de relatórios. 2.O sistema exibe a interface de relatórios. 3.O jogador faz um report detalhado da situação problemática. 4.O jogador envia para o sistema. 5.O sistema registra as informações e fornece um feedback ao jogador.
Resultado Esperado: | Criação do relatório realizada, registros atualizados e notificação enviada ao proprietário do campo.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | Criação de relatório
Casos de Teste: | Testar o funcionamento para criar um relatório e ter erro na criação.
Pré-Condição: | Jogador ter uma conta e solicitar a criação de um relatório
Procedimento: | 1.Navega até a seção de relatórios. 2.O sistema exibe a interface de relatórios. 3.O jogador faz um report não detalhado da situação problemática. 4.O jogador envia para o sistema. 5.O sistema não da baixa no relatório
Resultado Esperado: | Jogador notificado sobre o cancelamento do relatório, erro na criação.