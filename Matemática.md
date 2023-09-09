# Comandos de Matemática
## Apresentação
Os comandos desta categoria representam a interação com a matemática, é útil para usuário que querem fazer cálculos sem abrir ou baixar um software específico. Vale ressaltar que são funcionalidades simples e não substituem soluções especializadas. Os comandos desta categoria requerem um conhecido básico de matemática.

## Lista de Comandos Matemáticos
### [Plot](https://github.com/Yuri3358/sungbot/blob/master/commands/plot.py)
Este comando é o mais complexo da categoria até o momento, porém exige do usuário apenas uma noção de funções (afim e quadráticas) e do plano cartesiano (abscissas e ordenadas). Essa funcionalidade é feita com a biblioteca `matplotlib`, responsável pela renderização de gráficos na linguagem Python, sendo bastante utilizada na área de ciência de dados, por exemplo.

O `/plot` renderiza um gráfico a partir de uma função, o formato das linhas do gráfico está diretamente relacionado com o polinômio recebido. As funções devem ser enviadas no mesmo formato usado pelas linguagens de programação (asterisco para multiplicação, barra para divisão...). Além das expressões comuns, é possível trabalhar com funções trigonométricas usando as funções `sin()`, `cos()`, `tan()` (seno, cosseno e tangente, respectivamente).

#### Exemplo I: $3x^2 + 2x + 30$
<img src="https://i.imgur.com/5BmlMJ6.png" width="280px" height="250px">

#### Exemplo II: $sin(x) + tan(x) + cos(x)$
<img src="https://i.imgur.com/JdWDQLj.png" width="280px" height="250px">

#### Parâmetros

- Função: O polinômio que determinará o formato da linha do gráfico;
- Highlight_x: o ponto a ser destacado no eixo das abcissas (em geometria seria a largura), não pode haver vírgulas;
- Highlight_y: ponto a ser destacado no eixo das ordenadas (altura), também não pode haver vírgulas;

Forma de utilização: `/plot {função} [highlight_x] [highlight_y]`

### [Calculate](https://github.com/Yuri3358/sungbot/blob/master/commands/calc.py)

O comando `/calc` é utilizado para fazer operações aritméticas simples como somar, dividir, multiplicar e elevar a $x$ (sendo $x \in \mathbb{R}$). Essa funcionalidade é a mais simples da categoria, requisitando ao usuário somente a expressão a ser calculada.

Forma de utilização: `/calc {expressão}`
