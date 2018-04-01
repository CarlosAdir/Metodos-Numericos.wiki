Assim como na ideia de aproximar por ordem zero, também é possível com que tenhamos intervalos não iguais. E como no caso da ordem zero, teremos que os n intervalos terão o mesmo comprimento. Diferentemente do de ordem zero, escolheremos as extremidades de um determinado intervalo formando trapézios:

![](https://raw.githubusercontent.com/CarlosAdir/Metodos-Numericos/master/4/imagens/2_1.png)

Como cada área do trapézio é dada por:

<img src="https://latex.codecogs.com/gif.latex?I_i&space;=&space;\int_{t_i}^{t_{i&plus;1}}f(t)&space;dt&space;\approx&space;\underbrace{\left(t_{i&plus;1}-t_i&space;\right)}_{h}&space;\cdot&space;\dfrac{1}{2}\left(f(t_i)&space;&plus;&space;f(t_{i&plus;1})&space;\right&space;)" title="I_i = \int_{t_i}^{t_{i+1}}f(t) dt \approx \underbrace{\left(t_{i+1}-t_i \right)}_{h} \cdot \dfrac{1}{2}\left(f(t_i) + f(t_{i+1}) \right )" />

Então a soma de todos os trapézios fica:

<img src="https://latex.codecogs.com/gif.latex?I&space;=&space;\int_{a}^{b}f(t)&space;dt&space;\approx&space;\dfrac{h}{2}\left[f(a)&plus;f(b)&plus;2\sum_{i&space;=&space;1}^{n-1}&space;f(t_i)&space;\right&space;]" title="I = \int_{a}^{b}f(t) dt \approx \dfrac{h}{2}\left[f(a)+f(b)+2\sum_{i = 1}^{n-1} f(t_i) \right ]" />

Os exemplos são os mesmos dos [inputs](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:0:Inputs):

* [ ] [Exemplo 1](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:2:Exemplo1)
* [ ] [Exemplo 2](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:2:Exemplo2)
* [ ] [Exemplo 3](https://github.com/CarlosAdir/Metodos-Numericos/wiki/4:2:Exemplo3)
