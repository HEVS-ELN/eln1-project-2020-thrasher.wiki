ToDo :

ploter le schéma du filtre dans MATHLAB. 
Simulations LTSpice.
Mesures

Probe : 

![f1]
             ![f2]
* H(s) = (Rpr//Xcpr) / (R1+(Rpr//Xcpr))
     = Rpr / (Rpr*(R1*Cpr*S+1) + R1)
     = Rpr/(Rpr+R1) * 1/(1+S*C*R1*Rpr/(Rpr+R1))
* A = Rpr/(Rpr+R1) * 1/sqrt[1+(w*C*R1*Rpr/(Rpr+R1))^2] = Rpr/(Rpr+R1) * 1/sqrt[1+(tan(phi)^2] 
* Arg(H) = arctan(-wC*Rpr*R1/(Rpr+R1))
* Rpr = -R1*tan(Arg(H)) / (wcR1+tan(Arg(H)))

[f1]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{(Rpr//Xcpr)}{R1+(Rpr//Xcpr)}
[f2]: https://chart.apis.google.com/chart?cht=tx&chl=\frac{Rpr}{Rpr*(R1*Cpr*S+1) + R1}
