Nesta página, é demonstrado como funciona o armazenamento de cards usado no Projeto Gato Preto. Favor seguir essas diretrizes.

* Cards são implementadas a partir de **ScriptableObjects**, que são capazes de criar arquivos com dados serializados, que são lidos pelo sistema e convertidos em objetos C#.
* Os campos dos cards foram definidos em [#22](../issues/22). Comente nessa issue qualquer sugestão de mudança ou atualização.
* Para evitar conflitos, o desenvolvimento e alteração de cards DEVE ser feito na branch [_cards_](../tree/cards). Recomendo o SourceTree para controle de versão. Se estiver trabalhando em outra branch e quiser atualizar os cards, use o comando

    ``git rebase origin/cards``

Se acontecer algum problema (como conflitos), entre em contato com o Bruno.
* Pode ser que a especificação das cards mude (a classe que define o ScriptableObject). Isso sempre será feito na branch [_develop_](../tree/develop), portanto se estiver trabalhando na branch _cards_, mantenha a especificação atualizada usando o comando

    ``git rebase origin/develop``

antes de dar push nas suas cartas criadas, e verificar as mudanças, se existirem. Em caso de conflitos, entre em contato com o Bruno.
* Para criar um Card, garanta que esteja na branch _cards_, e na aba Project do Unity, clique com o botão direito na pasta "_Project/Data/Cards" e depois clique em Create>Card. Um arquivo CardData será criado. Dê um nome apropriado à ele.
* Para organizar, NÃO CRIE CARDS EM OUTRAS PASTAS, somente em "_Project/Data/Cards"!
* Preencha os campos apropriadamente. O identificador deve ser, de preferência, igual ao nome do arquivo, mas não faz diferença. Os sprites, devem ser, de preferência, de alta resolução e quadrados (p. ex: https://github.com/EngSoft-Grupo2/gatopreto/blob/interface/Assets/Images/big-boss-ceo-sitting-at-the-desk-with-laptop_3446-256.jpg)
* Nos campos "Decision Effects", mude o campo "Size" para mudar o número de atributos que a card vai modificar ao fazer a decisão correspondente. Os atributos foram definidos em [#5](../issues/5).
* O campo "Operation" define a operação que a card vai realizar:

    + SET: Iguala o valor do atributo do jogador ao valor escolhido
    + ADD: Adiciona ao valor do atributo do jogador o valor escolhido
    + MULTIPLY: Multiplica ao valor do atributo do jogador o valor escolhido

Este valor pode ser negativo e não-inteiro, mas lembre-se que o valor final do atributo do jogador será sempre truncado para um inteiro dentro de um intervalo pré-definido.
* No campo "Bibliography" é pra colocar as referências bibliográficas, em formato livre, que convenceram ao autor da card que as consequências das decisões escolhidas são parecidas no mundo real, por exemplo o link de um site ou livro. Essa informação é importante e não deve ser omitida.