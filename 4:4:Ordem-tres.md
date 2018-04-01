Da mesma maneira que temos a ordem dois, que utiliza a interpolação, a de ordem tres também utiliza a interpolação. Para isso, seria necessário que n fosse divisível por 3, e resolvemos isso dividindo o intervalo [a, b] em 3n intervalos de igual comprimento. E cada intervalo é então integrado separadamente utilizando uma função interpoladora de terceira ordem.

![](https://raw.githubusercontent.com/CarlosAdir/Metodos-Numericos/master/4/imagens/4_1.png)

Como cada área da curva cúbica é dada por:

<img src="https://latex.codecogs.com/gif.latex?I_i&space;=&space;\int_{t_{3i}}^{t_{3i&plus;3}}f(t)&space;\&space;dt&space;\approx&space;\dfrac{3h}{8}\left[f(t_{3i})&plus;3f(t_{3i&plus;1})&plus;3f(t_{3i&plus;2})&plus;f(t_{3i&plus;3})&space;\right&space;]" title="I_i = \int_{t_{3i}}^{t_{3i+3}}f(t) \ dt \approx \dfrac{3h}{8}\left[f(t_{3i})+3f(t_{3i+1})+3f(t_{3i+2})+f(t_{3i+3}) \right ]" />

Então a soma de todas as seções cúbicas fica:

<img src="https://latex.codecogs.com/gif.latex?I&space;=&space;\int_{a}^{b}f(t)&space;\&space;dt&space;\approx&space;\dfrac{3h}{8}\left[f(a)&plus;f(b)&plus;3\left(\sum_{i=1}^{n-1}f(t_{3i&plus;1})&plus;f(t_{3i&plus;2})&space;\right&space;)&plus;2&space;\sum_{i&space;=&space;1}^{n-1}f(t_{3i})&space;\right&space;]" title="I = \int_{a}^{b}f(t) \ dt \approx \dfrac{3h}{8}\left[f(a)+f(b)+3\left(\sum_{i=1}^{n-1}f(t_{3i+1})+f(t_{3i+2}) \right )+2 \sum_{i = 1}^{n-1}f(t_{3i}) \right ]" />

Os exemplos são os mesmos dos [inputs](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:0:Inputs):

* [ ] [Exemplo 1](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:4:Exemplo1)
* [ ] [Exemplo 2](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:4:Exemplo2)
* [ ] [Exemplo 3](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:4:Exemplo3)
