
Probe : 

![H]


![A]


![Arg]


![K]



![R]



![C]



[H]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{Rpr//Xcpr}{R_1%2BRpr//Xcpr}=\frac{Rpr}{Rpr*(R_1*Cpr*s%2B+1)%2BR_1}=\frac{Rpr}{Rpr%2BR_1}*\frac{1}{1%2B{\frac{s*C*R_1*Rpr}{Rpr%2BR_1}}}

[A]: https://chart.apis.google.com/chart?cht=tx&chl=A=\frac{Rpr}{Rpr%2BR1}*\frac{1}{\sqrt{1%2B(\frac{\omega*Cpr*R_1*Rpr}{Rpr%2BR_1})^2}}=\frac{Rpr}{Rpr%2BR_1}*\frac{1}{\sqrt{1%2Btan^2(\varphi)}} 

[Arg]: https://chart.apis.google.com/chart?cht=tx&chl=Arg(H)=\varphi=arctan(-\frac{\omega*Cpr*Rpr*R_1}{Rpr%2BR_1})

[K]: https://chart.apis.google.com/chart?cht=tx&chl=K=R1//Rpr=A*\sqrt{tan^2(\varphi)%2B1}

[R]: https://chart.apis.google.com/chart?cht=tx&chl=Rpr=\frac{R_1*K}{1-K}

[C]: https://chart.apis.google.com/chart?cht=tx&chl=Cpr=-\frac{atan(\varphi)*(R_1%2BRpr)}{R_1*Rpr*\omega}


Grâce aux formules, nous avons pu tracer les graphes de Rpr et Cpr sur matlab:

Nous avons choisi : R1 = 10Kohms et f = 20 KHz

![RprCprGraph](https://user-images.githubusercontent.com/54271069/80590655-93b43680-8a1c-11ea-97da-4dcfdeb86eb7.PNG)

Nous avons donc mesuré plusieurs valeurs pour Rpr et Cpr pour une fréquence de 20kHz:
![RprCprValues](https://user-images.githubusercontent.com/54271069/80590212-ce699f00-8a1b-11ea-87ac-d39daf81ab38.PNG)
Attention, nous avons inversé les valeurs des condensateurs, la 1 va en bas et la 5 en haut

Les simulations avec les valeurs du tableau sont dans l'onglet "Simulation"