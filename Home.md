# The Sungbot Wiki (A Wiki Sungbot)
## Apresentação
Esta é a wiki oficial do Projeto Sungbot, aqui você encontrará maiores detalhes sobre cada funcionalidade do bot. Essa produção é destinada para usuários curiosos e desenvolvedores que desejam fazer fork deste repositório.

## Comandos
O Sungbot provê de comandos úteis que facilitam o cotidiano dos usuários do Discord, além de entretê-los e informá-los. Para facilitar a catalogação, as funcionalidades foram dividas em 5 categorias:

- Consulta: comandos responsáveis por retornar informações de quaisquer natureza para o autor da interação;
- Economia: representa o sistema monetário do bot, responsáveis pela utilização da moeda virtual do mesmo;
- Jogos: servem para entreter os usuários com interações com o bot, são jogos simples de jogar;
- Matemática: categoria que engloba as funcionalidades que interagem com matemática, como gráficos e cálculos;
- Servidor: envolvem a configuração do servidor.

### Legendas
As seções de comandos possuem alguns símbolos para reduzir o excesso de texto na tela, principalmente para desenvolvedores de bots mais experientes, contudo, a compreensão destes marcadores não requer tempo e estudo aprofundado.

- Colchetes [ ]: os colchetes são utilizados para denotar parâmetros opcionais em comandos, isto é, argumento cuja a falta não compromete o funcionamento do comando;

- Chaves { }: as chaves representam argumentos obrigatórios, ou seja, caso não sejam passados, o comando não funcionará.

## Dependências
Para executar alguns comandos, o Sungbot requisita algumas variáveis de ambiente, que estão organizadas no arquivo .env. Tal arquivo deve ser adicionado à pasta raíz do projeto, no mesmo local do `main.py`. A seguir está o template a ser colocado no arquivo.

```env
PRIVATE_KEY_ID=""
PRIVATE_KEY=""
CLIENT_EMAIL=""
CLIENT_ID=""
AUTH_URI=""
TOKEN_URI=""
AUTH_PROVIDER=""
CLIENT_x509=""

TOKEN=""
SERPAPI_TOKEN=""
TOMORROW_TOKEN=""
MAD_CODE=""
```

###
