Agora que já conhecemos os algoritmos de ordem zero e ordem um, utilizaremos de ordem maior. Primeira coisa que devemos nos atentar, é que no algoritmo de ordem um estavamos integrando a função interpoladora de ordem um. Ou seja, interpolávamos cada intervalo por uma reta e integravamos nesse intervalo. O mesmo conceito é utilizado para os intervalos de ordem maior.

Agora que temos de ordem dois, assim como vimos nas interpolações na secção 3, devemos ter três pontos para podermos interpolar através de uma parábola. Mas para isso sempre será necessário que o intervalo [a, b] seja dividido em quantidade pares de intervalo, ou seja, n seja divisivel por 2. Para retirarmos esse problema, dividiremos o intervalo [a, b] em 2n intervalos de igual comprimento, e a integral em cada intervalo é a integral de uma parábola.

![](https://raw.githubusercontent.com/CarlosAdir/Metodos-Numericos/master/4/imagens/3_1.png)

Como cada área da parábola é dada por:

<img src="https://latex.codecogs.com/gif.latex?I_i&space;=&space;\int_{t_{2i}}^{t_{2i&plus;2}}&space;f(t)&space;\&space;dt&space;\approx&space;\dfrac{h}{3}\left[f(t_{2i})&plus;4f(t_{2i&plus;1})&plus;f(t_{2i&plus;2})&space;\right&space;]" title="I_i = \int_{t_{2i}}^{t_{2i+2}} f(t) \ dt \approx \dfrac{h}{3}\left[f(t_{2i})+4f(t_{2i+1})+f(t_{2i+2}) \right ]" />

Então a soma de todas as seções parabólicas fica:

<img src="https://latex.codecogs.com/gif.latex?I&space;=&space;\int_{a}^{b}&space;f(t)&space;\&space;dt&space;\approx&space;\dfrac{h}{3}\left[f(a)&plus;f(b)&plus;4&space;\sum_{i=0}^{n-1}f(t_{2i&plus;1})&plus;2&space;\sum_{i=1}^{n-1}f(t_{2i})&space;\right&space;]" title="I = \int_{a}^{b} f(t) \ dt \approx \dfrac{h}{3}\left[f(a)+f(b)+4 \sum_{i=0}^{n-1}f(t_{2i+1})+2 \sum_{i=1}^{n-1}f(t_{2i}) \right ]" />

Os exemplos são os mesmos dos [inputs](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:0:Inputs):

* [ ] [Exemplo 1](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:3:Exemplo1)
* [ ] [Exemplo 2](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:3:Exemplo2)
* [ ] [Exemplo 3](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:3:Exemplo3)
