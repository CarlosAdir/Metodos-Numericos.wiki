Se você faz algum curso que envolva calculo, provavelmente terá de resolver em algum momento uma Equação Diferencial Ordinária, ou seja, EDO. Existem EDOs lineares, que são mais simples e em um curso de Calculo se vê primeiro como resolvê-las.

Uma EDO linear é dada por:

<img src="https://latex.codecogs.com/gif.latex?y^{(n)}&space;=&space;\sum_{i&space;=&space;0}^{n-1}&space;a_i(t)&space;\cdot&space;y^{(i)}&space;&plus;&space;g(t)" title="y^{(n)} = \sum_{i = 0}^{n-1} a_i(t) \cdot y^{(i)} + g(t)" />

Que no caso em que ```n=1```, tem-se:

<img src="https://latex.codecogs.com/gif.latex?y'&space;=&space;a(t)&space;\cdot&space;y&space;&plus;&space;b(t)" title="y' = a(t) \cdot y + b(t)" />

Contudo, existem EDOs não lineares, como por exemplo:

<img src="https://latex.codecogs.com/gif.latex?y'&space;=&space;y^2" title="y' = y^2" />

Que no caso, com uma constante ```c```, a solução é:

<img src="https://latex.codecogs.com/gif.latex?y(t)&space;=&space;\dfrac{1}{c-t}" title="y(t) = \dfrac{1}{c-t}" />

Mas em geral, uma EDO é dada por:

<img src="https://latex.codecogs.com/gif.latex?y^{(n)}&space;=&space;f(t,&space;\&space;y,&space;\&space;y',&space;\&space;\cdots,&space;y^{(n-1)})" title="y^{(n)} = f(t, \ y, \ y', \ \cdots, y^{(n-1)})" />

Dependendo do caso, fica muito dificil ou impossivel de resolver a EDO algebricamente. Então recorre-se a métodos numéricos para sabermos valores próximos aos verdadeiros, quanto mais próximos melhor.

Contudo, existem limitações, é necessário que tenhamos uma condição inicial, que chamamos de ```valor inicial```. Além disso, é computacionalmente inviável calcular nos infinitos intervalos, e limitamos os calculos apenas na área de interesse.

Inicialmente, os métodos que utilizaremos serão aplicáveis somente para EDOs do tipo:

<img src="https://latex.codecogs.com/gif.latex?y'&space;=&space;f(t,&space;y);&space;\&space;\&space;t&space;\in&space;\left[a,&space;\&space;b&space;\right&space;];&space;\&space;\&space;y(a)&space;=&space;c" title="y' = f(t, y); \ \ t \in \left[a, \ b \right ]; \ \ y(a) = c" />

Mais a frente veremos como resolver EDOs de maior ordem.

* [X] [Os inputs](https://github.com/CarlosAdir/Metodos-Numericos/wiki/5:0:Inputs)
* [ ] [O método de Euler](https://github.com/CarlosAdir/Metodos-Numericos/wiki/5:1:Metodo-de-Euler)
* [ ] Os métodos de Taylor de maior ordem
* [ ] O método de Runge-Kutta
* [ ] Passos multiplos