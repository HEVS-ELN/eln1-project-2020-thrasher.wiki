ToDo :

ploter le schéma du filtre dans MATHLAB. 
Simulations LTSpice.
Mesures

Probe : 

* ![H1]

  ![H2]

  ![H3]

![A1]
* A = Rpr/(Rpr+R1) * 1/sqrt[1+(w*C*R1*Rpr/(Rpr+R1))^2] = Rpr/(Rpr+R1) * 1/sqrt[1+(tan(phi)^2] 
* Arg(H) = arctan(-wC*Rpr*R1/(Rpr+R1))
* Rpr = -R1*tan(Arg(H)) / (wcR1+tan(Arg(H)))

[H1]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{(Rpr//Xcpr)}{R1+(Rpr//Xcpr)}
[H2]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{Rpr}{Rpr*(R1*Cpr*S+1)+R1}
[H3]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{Rpr}{(Rpr+R1)}*\frac{1}{1_+_{\frac{S*C*R1*Rpr}{Rpr+R1}}}
[A1]: https://chart.apis.google.com/chart?cht=tx&chl=A=\frac{Rpr}{Rpr+R1}*\frac{1}{\sqrt{1+\frac{w*C*R1*Rpr}{(Rpr+R1)^2}}}=\frac{Rpr}{Rpr+R1}*\frac{1}{\sqrt{1+(tan(phi)^2}} 
