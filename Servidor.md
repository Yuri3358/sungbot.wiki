# Comandos de Servidor
## Apresentação
Os comandos pertencentes a essa categoria são responsáveis por alterar a estrutura do servidor em que são usados. Todas as funcionalidades presentes aqui requerem permissão extra para utilizá-lo, podendo ser permissões de moderação, administração ou proprietário do bot. O uso desse comando por um usuário comum irá retornar um erro informando da falta de permissões necessárias.

***

## Lista de Comandos de Servidor

### [Modo de Autodestruição](https://github.com/Yuri3358/sungbot/blob/master/commands/sdm.py)
Abreviado como M.A.D ou S.D.M (self-destruction mode), esse comando apaga todos os canais visíveis pelo bot, consequentemente excluindo as categorias. Essa funcionalidade está disponível somente para o proprietário do bot através do decorador `@is_owner()`.

Importante destacar que este comando é extremamente perigoso de usar, ao ponto de precisar de um código secreto de acionamento para evitar acidentes desastrosos. Ao excluir todos os chats é recomendável refletir cautelosamente, tendo em vista que os canais de texto podem armazenar conteúdos importantes e lembranças saudosas.

Para registrar um código de acionamento, você deve adicionar a variável `MAD_CODE` ao seu arquivo `.env`. Trate este código como uma senha, ou seja, não compartilhe a combinação para ninguém e nem automatize-a, pois a intenção é justamente evitar o fácil uso do comando. O tipo (string, float, int) do código fica ao critério do proprietário.

A engenharia por trás do comando é a seguinte: o bot lista todos os canais de texto e voz do servidor e os itera em um laço `for-in`, para cada iteração o canal é deletado através do método `.delete()`. Ao deletar todos os chats, uma mensagem será enviada para o autor confirmando que todos os chats foram deletados, além da contagem de canais apagados.

Forma de utilização: `/sdm {senha}`

***

### [Moderação](https://github.com/Yuri3358/sungbot/blob/master/commands/moderation.py)
Diferente do anterior, o comando de moderação se trata de um `SlashCommandGroup`, ou seja, ele representa um conjunto de comandos de mesma natureza que, devido a sua simplicidade, foram agrupados. Os comandos de moderação podem banir e expulsar membros e adicionar detalhes nas punições.

#### Ban
O comando de ban serve para banir um membro por tempo indeterminado, além disso, é possível apagar alguns dias de mensagens enviadas pelo infrator (através do parâmetro `dias de mensagens apagadas`). Para usar esse comando, o moderador deve ter a permissão `banir membros` habilitada. Ao banir o usuário, é retornado um "comprovante de seu banimento".

Forma de utilização: `/ban {membro} {motivo} [dias de mensagens apagadas]`

#### Kick
O comando de Kick funciona de maneira similar ao `/ban`, com uma diferença importante: ele expulsa o membro do servidor, porém este pode retornar no mesmo instante tendo o link de convite. O comando de expulsão é útil para advertências em infrações menores, consequentemente, direcionando o uso do `/ban` para infrações médias ou graves, dependendo das regras do servidor em questão. 