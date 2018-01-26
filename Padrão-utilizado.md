O padrão que estou utilizando tem as seguintes definições:
* As classes que decrevem devem terminar com "View" e só podem tratar de questões de exibição ou de coleta de dados.
* As classes que controlam quer a exibição quer o model devem terminar com "Control" e estão livre para se envolverem com questões de domínio (que não estejam reservadas ao model) ou de vizualização (que não estejam reservadas ao control).
* As classes de model e view não devem ter nenhuma referência ao Control.
* Classes de view não devem processar os seus dados de forma alguma, todo processamento deve estar no Control.
* Classes de view devem ser package-protected (sem modificador) bem como suas propriedades. Apenas o Control deve acessar essas propriedades.
* Apenas o control pode criar a view que controla.
* As classes de view e control que são utilizadas para adicionar ou remover são chamadas EditView e EditControl.