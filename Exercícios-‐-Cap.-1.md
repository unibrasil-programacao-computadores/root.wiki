# Exercícios - Capítulo 1

1) Conceitue:

    (a) algoritmo    

    (b) tipo de dados  

    (c) tipo abstrato de dados

2) Resolva as seguintes equacoes de recorrencia:

    (a) T(n) = T(n - 1) + c, c constante, n > 1; T(1) = 0

    (b) T(n) = T(n - 1) + n - 1; T(1) = 0

    (c) T(n) = 2T(n/2) + n - 1; T(1) = 0

3) Suponha dois algoritmos A e B com funções de complexidade de tempo dadas
   por A(n) = n<sup>2</sup> - n + 549 e B(n) = 49n + 49 respectivamente. Determine
   quais valores de n no conjunto dos numeros naturais para os quais A leva
   menos tempo para executar que B.

4) Determine o pior caso dos seguintes procedimentos em funcao de n:

(a)
 ```
procedure multmat (n: integer) {
    var i, j, k : integer;
    for i:=1 to n do {
        for j:=1 to n do begin {
            C[i,j] := 0;
            for k:=1 to n do {
                C[i,j] := C[i,j] + A[i,k] * B[k,j];
            }
        }
    }
}

```

(b)
```
function recursiva (n:integer) {
    if (n <= 1) {
        recursiva := 1;
    }
    else {
        recursiva := recursiva(n-1) + recursiva(n-1);
    } 
}
```


5) Considere o seguinte algoritmo (conhecido como "regra de Horner") para
   se calcular o valor de um polinomio de grau n dado por 

    $p(x) = \sum_{i=n}^0 a[i] \cdot x^i = a[n]\cdot x^n + a[n - 1]\cdot x^{n - 1} + \ldots + a[3]\cdot x^3 + a[2]\cdot x^2 + a[1]\cdot x + a[0]$

onde a[0..n] contem os coeficientes de cada termo do polinômio:

```
int function polinomio(int n, int x, int coef[n]) {
    int p = coef[0];
    for (int i = 1; i < n; i++) {
        p = x * p + coef[i];
    }
    return p;
}
```
- (a) Mostre os passos do processamento desse algoritmo para
      $x = 3$ e $p(x) = 4 x^4 + 8 x^3 + x + 2$.
   
- (b) Explique porque este algoritmo funciona.

- (c) Qual a complexidade do algoritmo (em funcao do grau do polinomio, n)?

6) Dois programas A e B foram analisados e os respectivos limites de pior
   caso foram determinados como sendo $150n * log(n)$ e $n^2$. Se possivel,
   responda às seguintes perguntas:

    (a) Qual dos programas tem melhor garantia de desempenho para valores
      grandes de n (n > 10000)?

    (b) Qual dos programas tem melhor garantia de desempenho para valores
      pequenos de n (n < 100)?

    (c) Qual programa executará mais rapido na média para n = 1000?

    (d) É possivel ao programa B executar mais rapido que A para todas
      as entradas possiveis?

## Exercícios Complementares

1. Resolva as seguinte relações de recorrências:

- (a) $T(n) = T(n/2) + 1$; $T(1) = 0$
- (b) $T(n) = T(n - 2) + 2$; $T(1) = 1$; $T(2) = 2$, para $n \ge 2$
- (c) $T(n) = 3(n - 1)$; $T(0) = 1$ 
