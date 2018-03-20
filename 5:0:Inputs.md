Para exemplos posteriores, é necessário comparar os valores da solução exata(obtida algebricamente) com a solução numérica através dos métodos. Quanto mais próximo do valor exato com um menor custo, melhor nosso algoritmo e assim teremos parâmetros para comparar os algoritmos.

Abaixo temos diversos exemplos das formas de EDOs e suas respectivas soluções algébricas, bem como uma tabela com valores aproximados na sexta casa decimal.

## Exemplo 1

<img src="https://latex.codecogs.com/gif.latex?y'&space;=&space;y&space;-&space;t^2&space;&plus;&space;1;&space;\&space;\&space;t&space;\in&space;\left[0,&space;2&space;\right&space;];&space;\&space;\&space;y(0)&space;=&space;0.5" title="y' = y - t^2 + 1; \ \ t \in \left[0, 2 \right ]; \ \ y(0) = 0.5" />

A solução exata é:

<img src="https://latex.codecogs.com/gif.latex?y(t)&space;=&space;-0.5&space;\cdot&space;e^{t}&plus;t^2&plus;2t&plus;1" title="y(t) = -0.5 \cdot e^{t}+t^2+2t+1" />

<img src="https://latex.codecogs.com/gif.latex?t" title="t" /> | <img src="https://latex.codecogs.com/gif.latex?y(t)" title="y(t)" />
----|-----
0   | 0.5
0.4 | 1.214088
0.8 | 2.127230
1.2 | 3.179942
1.6 | 4.283484
2   | 5.305472

## Exemplo 2

<img src="https://latex.codecogs.com/gif.latex?y'&space;=&space;y&space;\cdot&space;\tan&space;t&space;&plus;&space;t&space;-&space;3;&space;\&space;\&space;t&space;\in&space;\left[0,&space;1];&space;\&space;\&space;y(0)&space;=&space;-2" title="y' = y \cdot \tan t + t - 3; \ \ t \in \left[0, 1]; \ \ y(0) = -2" />

A solução exata é:

<img src="https://latex.codecogs.com/gif.latex?y(t)=\dfrac{c_1}{\cos&space;t}&plus;t\cdot&space;\tan&space;t&space;-&space;3&space;\tan&space;t&space;&plus;&space;1" title="y(t)=\dfrac{c_1}{\cos t}+t\cdot \tan t - 3 \tan t + 1" />

<img src="https://latex.codecogs.com/gif.latex?t" title="t" /> | <img src="https://latex.codecogs.com/gif.latex?y(t)" title="y(t)" />
----|-----
0   | -2
0.2 | -2.628604634
0.4 | -3.356375654
0.6 | -4.276813284
0.8 | -5.571177425
1   | -7.667262602