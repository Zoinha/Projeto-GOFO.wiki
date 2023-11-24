## Diagrama
![GOFO Class Diagram V1 0](https://github.com/Zoinha/Projeto---GOFO/assets/74273099/958c40c9-8c64-45e1-9137-6bd976f6e582)

## Descrição
Id Classe | Nome Classe | Descrição e Responsabilidade
-- | -- | --
1 | UserAccount | Uma classe abstrata (generalização) que contém as propriedades comuns entre um Jogador e um Proprietário de Campo.
2 | Player | Uma classe que herda de UserAccount. Ela permite que o jogador reserve campos de jogo e realize funcionalidades específicas do jogador.
3 | PlaygroundOwner | Uma classe que herda de UserAccount. Ela permite que um proprietário adicione (possua) campos de jogo, controle-os e realize funcionalidades adicionais.
4 | Playground | Uma classe que contém os atributos e operações realizadas em um Campo de Jogo, e é de propriedade de um Proprietário de Campo.
5 | PlayGroundSchedule | Cada classe deve ter a classe PlayGroundSchedule, que salva todos os horários de reserva do campo de jogo a cada dia e exibe todos os intervalos de tempo. Ela é usada para outras funcionalidades, como definir um cronograma (setSchedule) e exibir os slots de tempo livres (displayFreeSlots). Além disso, permite ao proprietário atualizar os horários do campo de jogo, se desejar.
6 | eWallet | Uma classe que tem a responsabilidade de controlar operações financeiras no sistema e pode ser conectada a um método externo como Fawry. Cada usuário deve ter uma eWallet associada a ela.
7 | Administrator | Uma classe capaz de realizar operações especiais relacionadas a campos de jogo, como excluir ou suspender um campo de jogo, visualizar todas as reclamações e realizar outras funcionalidades específicas.
8 | SystemUI | Uma classe de fronteira (boundary) para permitir que os usuários se cadastrem e façam login no sistema.
9 | PlayerUI | Uma classe de fronteira para permitir que os jogadores interajam com o sistema, reservem campos de jogo, etc.
10 | PlaygroundOwnerUI | Uma classe de fronteira para permitir que os proprietários interajam com o sistema, adicionem campos de jogo, revisem suas reservas atuais, etc.
11 | AdminUI | Uma classe de fronteira para permitir que os administradores controlem os campos de jogo, como ativar, suspender ou excluir um campo de jogo.