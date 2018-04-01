Da mesma maneira que temos a ordem dois e três, que utiliza a interpolação, a de ordem quatro também utiliza a interpolação. Para isso, seria necessário que n fosse divisível por 4, e resolvemos isso dividindo o intervalo [a, b] em 4n intervalos de igual comprimento. E cada intervalo é então integrado separadamente utilizando uma função interpoladora de quarta ordem.

![](https://raw.githubusercontent.com/CarlosAdir/Metodos-Numericos/master/4/imagens/5_1.png)

Como cada área da curva de quarta ordem é dada por:

<img src="https://latex.codecogs.com/gif.latex?I_i&space;=&space;\int_{t_{4i}}^{t_{4i&plus;4}}f(t)&space;\&space;dt&space;\approx&space;\dfrac{2h}{45}\left[7f(t_{4i})&plus;32f(t_{4i&plus;1})&plus;12f(t_{4i&plus;2})&plus;32f(t_{4i&plus;3})&plus;7f(t_{4i&plus;4})&space;\right&space;]" title="I_i = \int_{t_{4i}}^{t_{4i+4}}f(t) \ dt \approx \dfrac{2h}{45}\left[7f(t_{4i})+32f(t_{4i+1})+12f(t_{4i+2})+32f(t_{4i+3})+7f(t_{4i+4}) \right ]" />

Então a soma de todas as seções de quarta ordem fica:

<img src="https://latex.codecogs.com/gif.latex?I&space;\approx&space;\dfrac{2h}{45}\left[7f(t_{a})&plus;7f(b)&plus;32\left(\sum_{i=1}^{n-1}f(t_{4i&plus;1})&plus;f(t_{4i&plus;3})&space;\right&space;)&plus;12&space;\left(\sum_{i&space;=&space;1}^{n-1}&space;f(t_{4i&plus;2})&space;\right&space;)&plus;14\sum_{i&space;=&space;1}^{n-1}f(t_{4i})&space;\right&space;]" title="I \approx \dfrac{2h}{45}\left[7f(t_{a})+7f(b)+32\left(\sum_{i=1}^{n-1}f(t_{4i+1})+f(t_{4i+3}) \right )+12 \left(\sum_{i = 1}^{n-1} f(t_{4i+2}) \right )+14\sum_{i = 1}^{n-1}f(t_{4i}) \right ]" />

Os exemplos são os mesmos dos [inputs](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:0:Inputs):

* [ ] [Exemplo 1](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:5:1:Exemplo)
* [ ] [Exemplo 2](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:5:2:Exemplo)
* [ ] [Exemplo 3](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:5:3:Exemplo)
