# Descrição

**Matrizes esparsas** são matrizes nas quais a maioria das posições são preenchidas por zeros. Para estas matrizes, podemos economizar um espaço significativo de memória se apenas os termos diferentes de zero forem armazenados. As operações usuais sobre estas matrizes (somar, multiplicar, inverter, pivotar) também podem ser feitas em tempo muito menor se não armazenarmos as posições que contém zeros.

Uma maneira eficiente de representar estruturas com tamanho variável e/ou desconhecido é através de alocação encadeada, utilizando listas. Vamos usar esta representação para armazenar as matrizes esparsas.

Cada coluna da matriz será representada por uma lista linear circular com uma célula cabeça. Da mesma maneira, cada linha da matriz também será representada por uma lista linear circular com uma célula cabeça. Cada célula da estrutura, além das células-cabeça, representará os termos diferentes de zero da matriz e devem ter o seguinte tipo:

```
typedef struct celula_t *apontador;
typedef struct celula_t {
    apontador direita;
    apontador abaixo;
    int linha;
    int coluna;
    float valor;
} celula;
```

O campo `abaixo` deve ser usado para apontar para o próximo elemento diferente de zero na mesma coluna. O campo `direita` deve ser usado para apontar para o próximo elemento diferente de zero na mesma linha. 

Dada uma matriz `A`, para um valor `A(i, j)` diferente de zero, deverá haver uma célula com
- o campo `valor` contendo `A(i, j)`
- o campo `linha` contendo `i`
- o campo `coluna` contendo `j`.

Esta célula deverá pertencer à lista circular da linha `i` e também deverá pertencer à lista circular da coluna `j`. Em outras palavras, cada célula pertencerá a duas listas ao mesmo tempo. Para diferenciar as células cabeça, coloque -1 nos campos `linha` e `coluna` destas células. Considere a seguinte matriz esparsa

```math
A = 
\begin{bmatrix} 
50 & 0 & 0 & 0 \\ 
10 & 0 & 20 & 0 \\
0 & 0 & 0 & 0 \\
-30 & 0 & -60 & 5
\end{bmatrix}
```

A representação da matriz `A` pode ser vista na figura a seguir

![](https://github.com/unibrasil-programacao-computadores/root/wiki/images/sparse-matrix.gif)

Com esta representação, uma matriz esparsa $m \times n$ com $r$ elementos diferentes de zero gastará $m + n + r$ células. É bem verdade que cada célula ocupa vários bytes na memória; no entanto, o total de memória usado será menor do que as $m \times n$ posições necessárias para representar a matriz toda, desde que $r$ seja suficientemente pequeno. Dada a representação acima, o trabalho consiste em desenvolver cinco procedimentos (funções com retorno `void`) em C, conforme especificação abaixo:

- `le_matriz`: Este procedimento lê de algum arquivo de entrada os elementos diferentes de zero de uma matriz e monta a estrutura especificada acima. Considere que a entrada consiste dos valores de $m$ e $n$ (número de linhas e de colunas da matriz) seguidos de triplas $(i, j, valor)$ para os elementos diferentes de zero da matriz. Por exemplo, para a matriz acima, a entrada seria:

| 4 | 4 |  |
| :---:         |     :---:      |          ---: |
| 1 | 1  | 50.0 |
| 2 | 1  | 10.0 |
| 2 | 3  | 20.0 |
| 4 | 1  | -30.0 |
| 4 | 3  | -60.0 |
| 4 | 4  | 5.0 |

- `apaga_matriz`: Este procedimento devolve todas as células da matriz `A` para a área de memória disponível.

- `soma_matriz`: Este procedimento recebe como parâmetros duas matrizes `A` e `B`, devolvendo em `C` a soma de `A` com `B`.

- `multiplica_matriz`: Este procedimento recebe como parâmetros duas matrizes `A` e `B`, devolvendo em `C` o produto de `A` por `B`.

- `imprime_matriz`: Este procedimento imprime (uma linha da matriz por linha da saída) a matriz `A`, inclusive os elementos iguais a zero.

Para inserir e retirar células das listas que formam a matriz, crie procedimentos especiais para este fim. Por exemplo, um procedimento

- `insere_na_matriz` para inserir o valor $v$ na linha $i$, coluna $j$ da matriz `A` será útil tanto no procedimento `le_matriz` quanto no procedimento `soma_matriz`.

As matrizes a serem lidas para testar os procedimentos são:

- **Matriz A**:
```math
A = 
\begin{bmatrix} 
50 & 0 & 0 & 0 \\ 
10 & 0 & 20 & 0 \\
0 & 0 & 0 & 0 \\
-30 & 0 & -60 & 5
\end{bmatrix}
```

- **Matriz B**:
```math
B = \begin{bmatrix} 
50 & 30 & 0 & 0 \\ 
10 & 0 & -20 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & -5
\end{bmatrix}
```

# Entrega

- O exercício prático é **individual**.
- Data limite: **06/05/25 até às 23h59**
- O código e documentação devem ser disponibilizados no repositório privado criado para o Trabalho Prático 0.

# Roteiro

1. Fazer o checkout do repositório [root](https://github.com/unibrasil-programacao-computadores/root) da disciplina.

2. Copiar a pasta `matriz_esparsa` para o repositório privado criado para o Trabalho Prático 0.

3. Implemente as funções especificadas na descrição do trabalho.

# Documentação

1. Toda a documentação deve ser feita no arquivo `README.md` do repositório. Crie uma seção dedicada a este trabalho prático.

2. Faça uma explicação sucinta das estruturas de dados e decisões tomadas relativas aos casos e detalhes de especificação que porventura estejam omissos na descrição do trabalho.

3. Apresente um estudo da complexidade do tempo de execução das funções implementadas (notação $O$). A análise de complexidade deve ser feita em função de $m$, $n$ (dimensões da matriz) e $r$ (número de elementos diferentes de zero).

**Importante:** É obrigatório o uso de alocação dinâmica de memória para implementar as listas que representam as matrizes.


