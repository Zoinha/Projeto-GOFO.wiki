## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
User ID | válido | inválido
-- | -- | --
Agendamento do jogador | válido | válido
Resposta do integrante | Sim | Não
Pós Condição | Mensagem de sucesso | Mensagem de erro

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Média
Localização: | Aplicativo
Objetos de Teste: | Criação de time
Casos de Teste: | Testar o funcionamento para criar um time.
Pré-Condição: | Líder do time ter uma conta e solicitar a criação de um time
Procedimento: | 1.O jogador navega até a aba para criar o time. 2.O jogador insere as informações dos integrantes do time. 3.O sistema valida os dados e cria o time. 4.O jogador confirma as informações fornecidas. 5.O sistema envia e-mails para os integrantes. 6.O sistema armazena as informações.
Resultado Esperado: | Criação do time realizada, registros atualizados e notificação enviada ao líder do time.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | Criação de time
Casos de Teste: | Testar o funcionamento para criar um time e ter erro na criação.
Pré-Condição: | Líder do time ter uma conta e solicitar a criação de um time
Procedimento: | 1.O jogador navega até a aba para criar o time. 2.O jogador insere as informações dos integrantes do time. 3.O sistema valida os dados e cria o time. 4.O jogador confirma as informações fornecidas. 5.O sistema envia e-mails para os integrantes. 6.Os integrantes não respondem os e-mails. 7.O sistema cancela a criação do time
Resultado Esperado: | Proprietário notificado sobre o cancelamento do time, erro na criação.