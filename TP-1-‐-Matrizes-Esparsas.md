# Apresentação

**Matrizes esparsas** são matrizes nas quais a maioria das posições são preenchidas por zeros. Para estas matrizes, podemos economizar um espaço significativo de memória se apenas os termos diferentes de zero forem armazenados. As operações usuais sobre estas matrizes (somar, multiplicar, inverter, pivotar) também podem ser feitas em tempo muito menor se não armazenarmos as posições que contém zeros.

Uma maneira eficiente de representar estruturas com tamanho variável e/ou desconhecido é através de alocação encadeada, utilizando listas. Vamos usar esta representação para armazenar as matrizes esparsas.

Cada coluna da matriz será representada por uma lista linear circular com uma célula cabeça. Da mesma maneira, cada linha da matriz também será representada por uma lista linear circular com uma célula cabeça. Cada célula da estrutura, além das células-cabeça, representará os termos diferentes de zero da matriz e devem ter o seguinte tipo:

```
typedef apontador *celula;
typedef struct {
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

```math
A = 
\begin{bmatrix} 
50 & 0 & 0 & 0 \\ 
10 & 0 & 20 & 0 \\
0 & 0 & 0 & 0 \\
-30 & 0 & -60 & 5
\end{bmatrix}
```