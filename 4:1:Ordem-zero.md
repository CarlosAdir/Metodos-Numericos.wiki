O algoritmo de integração numérica de ordem zero consiste em dividir o intervalo [a, b] em n intervalos assim formando n+1 pontos:

<img src="https://latex.codecogs.com/gif.latex?t_0&space;<&space;t_1&space;<&space;t_2&space;<&space;\cdots&space;<&space;t_n" title="t_0 < t_1 < t_2 < \cdots < t_n" />

tais que t0 = a e tn = b.

E então calculamos a integral através da soma de diversos retângulos, e alturas do valor da função:

<img src="https://latex.codecogs.com/gif.latex?I&space;=&space;\int_{a}^{b}&space;f(t)&space;\&space;dt&space;\approx&space;\sum_{i&space;=&space;0}^{n-1}&space;(t_{i&plus;1}-t_{i})&space;\cdot&space;f(t_i^*)" title="I = \int_{a}^{b} f(t) \ dt \approx \sum_{i = 0}^{n-1} (t_{i+1}-t_{i}) \cdot f(t_i^*)" />

Em que

<img src="https://latex.codecogs.com/gif.latex?t_i&space;\in&space;\left[x_i,&space;\&space;x_{i&plus;1}&space;\right&space;)" title="t_i \in \left[x_i, \ x_{i+1} \right )" />

Assim, podemos ter infinitas configurações, tais como mudar o tamanho de intervalos, deixar os n intervalos iguais, fazer ti como o ponto médio ou não do intervalo e assim por diante. Um exemplo é como a figura abaixo mostra.

![](https://raw.githubusercontent.com/CarlosAdir/Metodos-Numericos/master/4/imagens/1_1.png)

Contudo, para os algoritmos elaborados, precisamos de algumas hipóteses tais como que os n intervalos tem mesmo comprimento. Assim, reduzimos boa parte das nossas possibilidades. Assim a integral vira:

<img src="https://latex.codecogs.com/gif.latex?I&space;=&space;\int_{a}^{b}&space;f(t)&space;\&space;dt&space;\approx&space;\sum_{i&space;=&space;0}^{n-1}&space;\underbrace{(t_{i&plus;1}-t_{i})}_{h}&space;\cdot&space;f(t_i^*)&space;=&space;h&space;\cdot&space;\sum_{i=0}^{n-1}f(t_i^*)" title="I = \int_{a}^{b} f(t) \ dt \approx \sum_{i = 0}^{n-1} \underbrace{(t_{i+1}-t_{i})}_{h} \cdot f(t_i^*) = h \cdot \sum_{i=0}^{n-1}f(t_i^*)" />

Mas ainda assim, temos muitas possibilidades e então mostraremos apenas da esquerda, da direita e central.

## Esquerda

Neste caso assumimos que

<img src="https://latex.codecogs.com/gif.latex?t_i^*&space;=&space;t_i" title="t_i^* = t_i" />

E portanto, a integral vira:

<img src="https://latex.codecogs.com/gif.latex?I&space;\approx&space;h&space;\cdot&space;\sum_{i=0}^{n-1}f(t_i)" title="I \approx h \cdot \sum_{i=0}^{n-1}f(t_i)" />

Os exemplos são os mesmos dos [inputs](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:0:Inputs):

* [ ] [Exemplo 1](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:1:Exemplo1)
* [ ] [Exemplo 2](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:1:Exemplo2)
* [ ] [Exemplo 3](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:1:Exemplo3)

## Direita

Neste caso assumimos que

<img src="https://latex.codecogs.com/gif.latex?t_i^*&space;=&space;t_{i&plus;1}" title="t_i^* = t_{i+1}" />

E portanto, a integral vira:

<img src="https://latex.codecogs.com/gif.latex?I&space;\approx&space;h&space;\cdot&space;\sum_{i=1}^{n}f(t_i)" title="I \approx h \cdot \sum_{i=1}^{n}f(t_i)" />

Os exemplos são os mesmos dos [inputs](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:0:Inputs):

* [ ] [Exemplo 1](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:4:Exemplo1)
* [ ] [Exemplo 2](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:5:Exemplo2)
* [ ] [Exemplo 3](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:6:Exemplo3)

## Central

Neste caso assumimos que

<img src="https://latex.codecogs.com/gif.latex?t_i^*&space;=&space;\frac{1}{2}\left(t_{i}&space;&plus;&space;t_{i&plus;1}&space;\right)" title="t_i^* = \frac{1}{2}\left(t_{i} + t_{i+1} \right)" />

E portanto, a integral vira:

<img src="https://latex.codecogs.com/gif.latex?I&space;\approx&space;h&space;\cdot&space;\sum_{i=0}^{n}f\left(\frac{1}{2}(t_i&plus;t_{i&plus;1})\right)" title="I \approx h \cdot \sum_{i=0}^{n}f\left(\frac{1}{2}(t_i+t_{i+1})\right)" />

Os exemplos são os mesmos dos [inputs](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:0:Inputs):

* [ ] [Exemplo 7](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:7:Exemplo1)
* [ ] [Exemplo 8](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:8:Exemplo2)
* [ ] [Exemplo 9](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:9:Exemplo3)