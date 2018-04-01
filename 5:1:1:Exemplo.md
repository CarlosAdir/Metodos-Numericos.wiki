O Exemplo 1 pode ser encontrado [clicando aqui](https://github.com/CarlosAdir/Metodos-Numericos/wiki/5:0:Inputs). Aqui é apenas comparação com os resultados do [Método de Euler](https://github.com/CarlosAdir/Metodos-Numericos/wiki/5:1:Metodo-de-Euler) e o exato que é mostrado no exemplo 1.

# A teoria

O primeiro exemplo que iremos abordar será resolver a EDO:

<img src="https://latex.codecogs.com/gif.latex?\begin{cases}y'(t)&space;=&space;y&space;-&space;t^2&space;&plus;&space;1&space;\\&space;y(0)&space;=&space;0.5\end{cases}" title="\begin{cases}y'(t) = y - t^2 + 1 \\ y(0) = 0.5\end{cases}" />

E portanto nossas condições iniciais:

* [a, b] = [0, 2]
* f(t, y) = y - t^2 + 1
* y(0) = 0.5
* n = 5

Então como y(0) = 0.5 podemos encontrar o valor 

<img src="https://latex.codecogs.com/gif.latex?y(t)&space;=&space;-0.5\cdot&space;e^{t}&plus;t^2&plus;2t&plus;1" title="y(t) = -0.5\cdot e^{t}+t^2+2t+1" />

# Resultados

![](https://raw.githubusercontent.com/CarlosAdir/Metodos-Numericos/master/5/imagens/1_1.png)