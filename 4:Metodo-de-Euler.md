# Introdução

Nós temos uma EDO:

<img src="https://latex.codecogs.com/gif.latex?\dfrac{dy}{dt}&space;=&space;f(t,&space;y)" title="\dfrac{dy}{dt} = f(t, y)" />

quando t está no intervalo [a, b] and temos um valor inicial y(a) = c.

Então iremos fazer a técnica interativa com n passos.

# Exemplo 1

O primeiro exemplo que iremos abordar será resolver a EDO:

<img src="https://latex.codecogs.com/gif.latex?\begin{cases}y'(t)&space;=&space;y&space;-&space;t^2&space;&plus;&space;1&space;\\&space;y(0)&space;=&space;0.5\end{cases}" title="\begin{cases}y'(t) = y - t^2 + 1 \\ y(0) = 0.5\end{cases}" />

E portanto nossas condições iniciais:

* [a, b] = [0, 2]
* f(t, y) = y - t^2 + 1
* y(0) = 0.5
* n = 5

A solução genérica sem saber o valor de y(0) = 0.5 é então:

y(t) = c_1 * e^t + t^2 + 2t + 1

Então como y(0) = 0.5 achamos o valor de c_1 = -0.5

y(t) = -0.5 * e^t + t^2 + 2t + 1

# Exemplo 2

O segundo exemplos que iremos abordar será com os condições iniciais:

* [a, b] = [0, 3]
* 



