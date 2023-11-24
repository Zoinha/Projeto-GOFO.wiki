## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
Campo | válido | inválido
-- | -- | --
Relatórios | Positivos | Negativos
Suspensão | Negada | Aceita
Pós Condição | Campo presente | Campo deletado

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Baixa
Localização: | Aplicativo
Objetos de Teste: | O administrador analisa os relatos e decide se deleta ou não o campo do sistema
Casos de Teste: | Testar o funcionamento de notificações sobre relatos para suspensão de campos e após suspenso, decide entre deletar ou não o mesmo
Pré-Condição: | Administrador autenticado no sistema
Procedimento: | 1.O administrador recebe relatos de um campo. 2.O sistema mostra as informações sobre o campo. 3.Após suspender o campo, o administrador deleta o mesmo.
Resultado Esperado: | Campo deletado.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | O administrador analisa os relatos e decide se deleta ou não o campo do sistema
Casos de Teste: | Testar o funcionamento de notificações sobre relatos para suspensão de campos e após suspenso, decide entre deletar ou não o mesmo
Pré-Condição: | Administrador autenticado no sistema
Procedimento: | 1.O administrador recebe relatos de um campo. 2.O sistema mostra as informações sobre o campo. 3.Após analise o administrador não deleta o campo, mas o deixa suspenso.
Resultado Esperado: | Campo suspenso, não deletado.