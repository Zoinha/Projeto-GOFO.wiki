## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
Campo | válido | inválido
-- | -- | --
Campo | Disponível | indisponível
Relatórios | Positivos | Negativos
Suspensão | Negada | Aceita
Pós Condição | Campo sem suspensão | Campo suspendido

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Baixa
Localização: | Aplicativo
Objetos de Teste: | Notificar o administrador sobre relatos que podem suspender um campo
Casos de Teste: | Testar o funcionamento de notificações sobre relatos para suspensão de campos
Pré-Condição: | Administrador autenticado no sistema
Procedimento: | 1.O administrador recebe relatos de um campo. 2.O sistema mostra as informações sobre o campo. 3.Após analise o administrador suspende o campo.
Resultado Esperado: | Suspensão bem-sucedida do campo.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | Notificar o administrador sobre relatos que podem suspender um campo
Casos de Teste: | Testar o funcionamento de notificações sobre relatos para suspensão de campos
Pré-Condição: | Administrador autenticado no sistema
Procedimento: | 1.O administrador recebe relatos de um campo. 2.O sistema mostra as informações sobre o campo. 3.Após analise o administrador não suspende o campo.
Resultado Esperado: | Suspensão negada do campo.