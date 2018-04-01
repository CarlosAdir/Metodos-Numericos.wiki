O algoritmo de integração numérica de ordem zero consiste em dividir o intervalo [a, b] em n intervalos assim formando n+1 pontos:

<img src="https://latex.codecogs.com/gif.latex?t_0,&space;\&space;t_1,&space;\&space;\cdots,&space;\&space;t_n" title="t_0, \ t_1, \ \cdots, \ t_n" />

tais que t0 = a e tn = b.

E então calculamos a integral através da soma de diversos retângulos, e alturas do valor da função:

<img src="https://latex.codecogs.com/gif.latex?I&space;=&space;\int_{a}^{b}&space;f(t)&space;\&space;dt&space;\approx&space;\sum_{i=0}^{n-1}&space;h&space;\cdot&space;f(t_i^{*})=h&space;\cdot&space;\sum_{i=0}^{n-1}f(t_{i}^{*})" title="I = \int_{a}^{b} f(t) \ dt \approx \sum_{i=0}^{n-1} h \cdot f(t_i^{*})=h \cdot \sum_{i=0}^{n-1}f(t_{i}^{*})" />

Em que

<img src="https://latex.codecogs.com/gif.latex?t_i&space;\in&space;\left[x_i,&space;\&space;x_{i&plus;1}&space;\right&space;)" title="t_i \in \left[x_i, \ x_{i+1} \right )" />

Assim, podemos ter infinitas configurações, tais como mudar o tamanho de intervalos, deixar os n intervalos iguais, fazer ti como o ponto médio ou não do intervalo e assim por diante. Um exemplo é como a figura abaixo mostra.

![](https://raw.githubusercontent.com/CarlosAdir/Metodos-Numericos/master/4/imagens/1_1.png)

Mas as que mostraremos serão da esquerda, da direita e central.

## Esquerda

## Direita

## Central

