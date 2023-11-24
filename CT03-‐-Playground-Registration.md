## Tabela de Cenário
  |   |  
-- | -- | --
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção

## Tabela de Decisão
Campo | válido | inválido
-- | -- | --
Tamanho | válido | inválido
Preço | válido | inválido
Horários | válido | inválido
Pós Condição | Página do campo | Dados inválidos

## Fluxo de teste
Contador: | 001
-- | --
Criticidade: | Média
Localização: | Aplicativo
Objetos de Teste: | Adição do campo no sistema
Casos de Teste: | Testar o funcionamento para adicionar um campo.
Pré-Condição: | Proprietário do campo ter uma conta
Procedimento: | 1.O proprietário inicia criando um perfil no aplicativo. 2.Ao solicitar o registro do campo, o proprietário fornece informações essenciais sobre o mesmo. 3.O administrador do sistema realiza uma análise minuciosa de todas as informações fornecidas para o campo. 4.Após a análise, o administrador do sistema aprova o registro do campo. 5.Com a aprovação, o administrador do sistema formaliza e completa o processo de registro do campo no sistema.
Resultado Esperado: | Adição do campo realizada, registros atualizados e notificação enviada ao proprietário do campo.

Contador: | 002
-- | --
Criticidade: | Alta
Localização: | Aplicativo
Objetos de Teste: | Adição do campo no sistema
Casos de Teste: | Testar o funcionamento para adicionar um campo e ter erro no cadastro.
Pré-Condição: | Proprietário do campo ter uma conta e informar dados errados ou não informar dados
Procedimento: | 1.O proprietário inicia criando um perfil no aplicativo. 2.Ao solicitar o registro do campo, o proprietário fornece informações sobre o mesmo. 3.O administrador do sistema realiza uma análise minuciosa de todas as informações fornecidas para o campo. 4.Após a análise, o administrador do sistema reprova o registro do campo. 5.O proprietário é notificado
Resultado Esperado: | Proprietário notificado sobre o reprovação do cadastro, erro no cadastro.