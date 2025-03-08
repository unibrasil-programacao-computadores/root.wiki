                    ALGORITMOS E ESTRUTURAS DE DADOS II

                       Primeira lista de exercicios

1) Conceitue:

    (a) algoritmo    

    (b) tipo de dados  

    (c) tipo abstrato de dados

2) Resolva as seguintes equacoes de recorrencia:

    (a) T(n) = T(n - 1) + c, c constante, n > 1; T(1) = 0

    (b) T(n) = T(n - 1) + n - 1; T(1) = 0

    (c) T(n) = 2T(n/2) + n - 1; T(1) = 0

    (d) T(n) = T(n/2) + 1 ; T(1) = 1

    (e) T(n) = 2T(n/2) + 1 ; T(1) = 1

    (f) T(n) = T(n - 1) + 2<sup>n</sup>; T(0) = 1

3) Suponha dois algoritmos A e B com funções de complexidade de tempo dadas
   por A(n) = n<sup>2</sup> - n + 549 e B(n) = 49n + 49 respectivamente. Determine
   quais valores de n no conjunto dos numeros naturais para os quais A leva
   menos tempo para executar que B.

4) Considere o algoritmo `Pesquisa` a seguir. Suponha que a operacao crucial é o fato
   de inspecionar um elemento. Neste caso o algoritmo inspeciona os n
   elementos, o que de alguma forma lhe permite descartar 1/3 deles;
   entao ele faz uma chamada recursiva sobre os 2/3 restantes.

    (a) Escreva a relacao de recorrencia que descreva este comportamento
   
    (b) Determine a forma fechada da relação de recorrência

```
Pesquisa (n) {
   if (n <= 1) {
       "inspecione elemento" e termine
   } else {
      para cada um dos n elementos "inspecione elemento"
      Pesquisa( 2n/3 );
   }
}
```

5) Determine o pior caso dos seguintes procedimentos em funcao de n:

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


6) Considere o seguinte algoritmo (conhecido como "regra de Horner") para
   se calcular o valor de um polinomio de grau n dado por 

    $p(x) = \sum_{i=0}^n a[i] \cdot x^i$

onde a[0..n] contem os coeficientes de cada termo do polinômio:

```
int function polinomio(int n, int x, int a[max]) {
    int p;
    p = 0;
    for (int i = n; i > 0; i++) {
        p = x * p + a[i];
        polinomio = p;
    }
}
```
   (a) Mostre os passos do processamento desse algoritmo para
      $x = 3$ e $p(x) = 4 x^4 + 8 x^3 + x + 2$.
   
   (b) Explique porque este algoritmo funciona.

   (c) Qual a complexidade do algoritmo (em funcao do grau do polinomio, n)?

9) Dois programas A e B foram analisados e os respectivos limites de pior
   caso foram determinados como sendo $150n * log(n)$ e $n^2$. Se possivel,
   responda às seguintes perguntas:

    (a) Qual dos programas tem melhor garantia de desempenho para valores
      grandes de n (n > 10000)?

    (b) Qual dos programas tem melhor garantia de desempenho para valores
      pequenos de n (n < 100)?

    (c) Qual programa executará mais rapido na média para n = 1000?

    (d) É possivel ao programa B executar mais rapido que A para todas
      as entradas possiveis?
