# Método iterativo Gauss-Jacobi

O Método iterativo de Gauss-Jacobi é um método que tem por objetivo chegar à solução de um sistema de equações lineares, chutando um valor inicial de solução. A partir desse valor, o algoritmo é recalculado várias vezes, e chega cada vez mais perto da solução do sistema.

É bastante utilizada para resolução de sistemas de pequenas dimensões, ou de sistemas esparsos, isto é, com grande quantidade de elementos com valor 0.

> Método iterativo é um procedimento que gera várias soluções aproximadas que vão melhorando à medida que o procedimento é repetido, ou seja, iterado.

## Descrição

Dada uma **matriz quadrada** de <img src="https://latex.codecogs.com/svg.latex?\inline&space;n" title="n" /> equações lineares:  

<img src="https://latex.codecogs.com/svg.latex?\inline&space;Ax&space;=&space;b" title="Ax = b"  height='15px'/>

em que:  

<img src="https://latex.codecogs.com/svg.latex?\inline&space;A&space;=&space;\begin{bmatrix}&space;&a_{11}&space;&a_{12}&space;&...&space;&a_{1n}&space;\\&space;&a_{21}&space;&a_{22}&space;&...&space;&a_{2n}&space;\\&space;&...&space;&...&space;&...&space;&...&space;\\&space;&a_{n1}&space;&a_{n2}&space;&...&space;&a_{nn}&space;\end{bmatrix}" title="A = \begin{bmatrix} &a_{11} &a_{12} &... &a_{1n} \\ &a_{21} &a_{22} &... &a_{2n} \\ &... &... &... &... \\ &a_{n1} &a_{n2} &... &a_{nn} \end{bmatrix}" height='100px'/>
<img src="https://latex.codecogs.com/svg.latex?\inline&space;x&space;=&space;\begin{bmatrix}&space;&x_{1}&space;&&space;\\&space;&x_{2}&space;&&space;\\&space;&...&space;&&space;\\&space;&x_{n}&space;&&space;\end{bmatrix}" title="x = \begin{bmatrix} &x_{1} & \\ &x_{2} & \\ &... & \\ &x_{n} & \end{bmatrix}" height='100px'/>

<img src="https://latex.codecogs.com/svg.latex?\inline&space;b&space;=&space;\begin{bmatrix}&space;&b_{1}&space;&&space;\\&space;&b_{2}&space;&&space;\\&space;&...&space;&&space;\\&space;&b_{n}&space;&&space;\end{bmatrix}" title="b = \begin{bmatrix} &b_{1} & \\ &b_{2} & \\ &... & \\ &b_{n} & \end{bmatrix}"  height='100px'/>

A matriz <img src="https://latex.codecogs.com/svg.latex?\inline&space;A" title="A" /> pode ser dividida em uma matriz que contém apenas os elementos da diagonal somado a uma matriz que contém o resto dos elementos:
<img src="https://latex.codecogs.com/svg.latex?\inline&space;A&space;=&space;D&space;&plus;&space;R" title="A = D + R" />, onde:

<img src="https://latex.codecogs.com/svg.latex?\inline&space;D&space;=&space;\begin{bmatrix}&space;&{\color{Red}&space;a_{11}}&space;&0&space;&...&space;&0&space;\\&space;&0&space;&{\color{Red}&space;a_{22}}&space;&...&space;&0&space;\\&space;&...&space;&...&space;&...&space;&...&space;\\&space;&0&space;&0&space;&...&space;&{\color{Red}&space;a_{nn}}&space;\end{bmatrix}" title="D = \begin{bmatrix} &{\color{Red} a_{11}} &0 &... &0 \\ &0 &{\color{Red} a_{22}} &... &0 \\ &... &... &... &... \\ &0 &0 &... &{\color{Red} a_{nn}} \end{bmatrix}" height='100px'/>

<img src="https://latex.codecogs.com/svg.latex?\inline&space;R&space;=&space;\begin{bmatrix}&space;&0&space;&{\color{Blue}&space;a_{12}}&space;&...&space;&{\color{Blue}&space;a_{1n}}&space;\\&space;&{\color{Blue}&space;a_{21}}&space;&0&space;&...&space;&{\color{Blue}&space;a_{2n}}&space;\\&space;&...&space;&...&space;&...&space;&...&space;\\&space;&{\color{Blue}&space;a_{n1}}&space;&{\color{Blue}&space;a_{n2}}&space;&...&space;&0&space;\end{bmatrix}" title="R = \begin{bmatrix} &0 &{\color{Blue} a_{12}} &... &{\color{Blue} a_{1n}} \\ &{\color{Blue} a_{21}} &0 &... &{\color{Blue} a_{2n}} \\ &... &... &... &... \\ &{\color{Blue} a_{n1}} &{\color{Blue} a_{n2}} &... &0 \end{bmatrix}" height='100px'/>

O sistema de equações lineares pode ser reescrito como:

<img src="https://latex.codecogs.com/svg.latex?\inline&space;Ax&space;=&space;b&space;\newline&space;(D&space;&plus;&space;R)x&space;=&space;b\newline&space;Dx&space;&plus;&space;Rx&space;=&space;b\newline&space;Dx&space;=&space;b&space;-&space;Rx" title="Ax = b \newline (D + R)x = b\newline Dx + Rx = b\newline Dx = b - Rx" />  


Isolando o <img src="https://latex.codecogs.com/svg.latex?\inline&space;x" title="x" />:

<img src="https://latex.codecogs.com/svg.latex?\inline&space;x^{(k&plus;1)}&space;=&space;D^{-1}(b&space;-&space;Rx^{k})" title="x^{(k+1)} = D^{-1}(b - Rx^{k})" />

E essa é a equação utilizada pelo método, onde substitui-se <img src="https://latex.codecogs.com/svg.latex?\inline&space;x" title="x" /> repetidamente para obter resultados cada vez mais aproximados.

## Convergência

A convergência é garantida:

### Se o raio espectral <img src="https://latex.codecogs.com/svg.latex?\inline&space;\rho&space;(M)&space;<&space;1" title="\rho (M) < 1" />, sendo <img src="https://latex.codecogs.com/svg.latex?\inline&space;M&space;=&space;-D^{-1}R" title="M = -D^{-1}R" />
> Raio espectral é o maior autovalor em módulo. Muito trabalhoso de testar

### Se a matriz <img src="https://latex.codecogs.com/svg.latex?\inline&space;A" title="A" /> for **diagonalmente dominante** 
> <img src="https://latex.codecogs.com/svg.latex?\inline&space;a_{ii}" title="a_{ii}" /> é sempre maior que o somatório de <img src="https://latex.codecogs.com/svg.latex?\inline&space;a_{ij}" title="a_{ij}" />.

#### Exemplo
A matriz é diagonalmente dominante?  
<img src="https://latex.codecogs.com/svg.latex?\inline&space;A&space;=&space;\begin{bmatrix}&space;{\color{Teal}&space;1}&space;&2&space;&3\\&space;4&space;&{\color{Teal}&space;5}&space;&6\\&space;7&space;&8&space;&{\color{Teal}&space;9}\\&space;\end{bmatrix}" title="A = \begin{bmatrix} {\color{Teal} 1} &2 &3\\ 4 &{\color{Teal} 5} &6\\ 7 &8 &{\color{Teal} 9}\\ \end{bmatrix}" />

É necessário que ela cumpra os seguintes critérios:  
<img src="https://latex.codecogs.com/svg.latex?\inline&space;a_{11}&space;>&space;a_{12}&space;&plus;&space;a_{13}\newline&space;a_{22}&space;>&space;a_{21}&space;&plus;&space;a_{23}\newline&space;a_{3}&space;>&space;a_{31}&space;&plus;&space;a_{32}\newline" title="a_{11} > a_{12} + a_{13}\newline a_{22} > a_{21} + a_{23}\newline a_{3} > a_{31} + a_{32}\newline" />

Nesse caso é ```falso```, pois, substituindo na primeira linha:  
<img src="https://latex.codecogs.com/svg.latex?1&space;<&space;2&space;&plus;&space;3" title="1 < 2 + 3" />

## Critério de parada

Um critério de parada muito utilizado é dado pela equação:

<img src="https://latex.codecogs.com/svg.latex?\inline&space;\frac{\left&space;\|&space;x^{(k)}&space;-&space;x^{(k-1)}&space;\right&space;\|}{\left&space;\|&space;x^{(k)}&space;\right&space;\|}&space;<&space;\varepsilon" title="\frac{\left \| x^{(k)} - x^{(k-1)} \right \|}{\left \| x^{(k)} \right \|} < \varepsilon" height='70px' />  

Onde <img src="https://latex.codecogs.com/svg.latex?\inline&space;\varepsilon" title="\varepsilon" /> é um valor muito pequeno próximo de 0.
O que essa equação faz é medir a distância entre os resultados. Se essa distância for muito pequena, menor ainda que <img src="https://latex.codecogs.com/svg.latex?\inline&space;\varepsilon" title="\varepsilon" />, significa que o valor de <img src="https://latex.codecogs.com/svg.latex?\inline&space;x" title="x" /> é muito próximo do resultado do sistema.  

## Referências

https://www.ime.unicamp.br/~valle/Teaching/2015/MS211/Aula9.pdf  
http://www-di.inf.puc-rio.br/~tcosta/cap32.htm  
https://www.youtube.com/watch?v=wQ_-IKln3pY  
https://pt.wikipedia.org/wiki/Método_de_Jacobi  