# Grupo 1 - Sequenciais Simples

1. Fazer um programa em C que pergunta um valor em metros e imprime o
correspondente em decímetros, centímetros e milímetros.

2. Fazer um programa em C que imprime uma tabela com a tabuada de 1 a 9

3. Fazer um programa que solicita um número decimal e imprime o
correspondente em hexa e octal.

4. Fazer um programa em "C" que pergunte um valor em graus Fahrenheit e
imprime no vídeo o correspondente em graus Celsius. Usar uma variável double para ler o valor em Fahrenheit e a fórmula
C=(f-32.0) * (5.0/9.0).

5. Fazer um programa em "C" que solicite 2 números e informe:

    a) A soma dos números;

    b) O produto do primeiro número pelo quadrado do segundo;

    c) O quadrado do primeiro número;

    d) A raiz quadrada da soma dos quadrados;

    e) O seno da diferença do primeiro

# Grupo 2 - Comandos de controle de fluxo

1. Faça um programa em "C" que lê dois valores e imprime:
    - se o primeiro valor for menor que o segundo, a lista de valores do primeiro até
o segundo;
    - se o primeiro valor for menor que o segundo a lista de valores do segundo até
o primeiro em ordem decrescente;
    - se ambos forem iguais a mensagem "valores iguais".

2. Fazer um programa que imprime a tabela ASCII (código decimal, código hexa,
caracter) para os códigos de 0 a 127.

3. Fazer um programa em "C" que lê o preço de um produto e inflaciona esse
preço em 10% se ele for menor que 100 e em 20% se ele for maior ou igual a 100.

4. Fazer um programa que lê um valor, um operador (+,-,*,/) e outro valor e
imprime o resultado da expressão: `<valor 1> <operador> <valor 2>` 

5. Escrever um programa em "C" que solicita as notas das duas provas feitas por
cada um dos alunos de uma turma (as notas tem de estar no intervalo [0 10]) e
imprime para cada um a média das notas. O programa deve parar
imediatamente após ter sido digitado o valor 50 para a nota da primeira prova.

# Grupo 3 - Funções

1. Fazer uma função que cacula a enésima potência de uma variável real x: $f(x, n) = x^n$

2. Fazer uma função que calcula o fatorial de um número. Implementar uma versão recursiva e uma versão com laço.

3. Dado que podemos calcular $e^x$ por: $e^x = 1 + x + x^2/2! + x^3/3! + ...$, fazer um programa em "C" que lê um valor para $x$ e calcula o valor de
$e^x$. O valor deve ser calculado enquanto o termo calculado for maior que 10<sup>-6</sup>.

4. Fazer um programa em "C" que solicita o total gasto pelo cliente de
uma loja, imprime as opções de pagamento, solicita a opção desejada e
imprime o valor total das prestações (se houverem).

1) Opção: a vista com 10% de desconto
2) Opção: em duas vezes (preço da etiqueta)
3) Opção: de 3 até 10 vezes com 3% de juros ao mês (somente para compras
acima de R$ 100,00).

    - Observação: fazer uma função que imprime as opções solicita a opção desejada e retorna
a opção escolhida. No programa principal, testar a opção escolhida e ativar a
função correspondente (uma função para cada opção).

# Grupo 4 - Ponteiros

1. Procure determinar quais valores são impressos ao final deste programa.
Confira sua resposta implementando e executando cada program. Execute-o passo a passo
conferindo o valor das variáveis em cada momento.

a) 
```
void main() {
  int a, b, * c;
  a = 3;
  b = 4;
  c = & a;
  b++;
  * c = a + 2;
  printf("%d %d", a, b);
}
```

b) 

```
void main() {
  int a, b, * c;
  a = 4;
  b = 3;
  c = & a;
  * c = * c + 1;
  c = & b;
  b = b + 4;
  printf("%d %d %d", a, b, * c);
}
```

c) 

```
void main() {
  int a, b, * c, * d, * f;
  a = 4;
  b = 3;
  c = & a;
  d = & b;
  * c /= 2;
  f = c;
  c = d;
  d = f;
  printf("%d %d", * c, * d);
}
```

d)

```
int calcula(int);

void main() {
  int a, b, c;
  char d;
  a = 1;
  b = 2;
  c = 3;
  d = 'A';
  a += b * c;
  d = (a > 7) ? d - 1 : d + 1;
  b = calcula(b);
  c = calcula(calcula(a));
  a = c++;
  printf("%d - %d - %d - %c\n", a, b, c, d);
}

int calcula(int x) {
  int i;
  if ((x = x * 2) > 5) return (x + 3);
  for (i = 0; i < 10; i++) {
    if (i < 5) continue;
    if (x > 8) break;
    x += 2;
  }
  return (x);
}
```