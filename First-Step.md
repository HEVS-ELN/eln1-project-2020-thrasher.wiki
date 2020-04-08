ToDo :

ploter le schéma du filtre dans MATHLAB. 
Simulations LTSpice.
Mesures

Probe : 

* ![H1]

  ![H2]

  ![H3]

* ![A1]

* Arg(H) = arctan(-wC*Rpr*R1/(Rpr+R1))
* Rpr = -R1*tan(Arg(H)) / (wcR1+tan(Arg(H)))

[H1]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{(Rpr//Xcpr)}{R1%2B(Rpr//Xcpr)}=\frac{Rpr}{Rpr*(R1*Cpr*S%2B+1)%2BR1}=\frac{Rpr}{(Rpr%2BR1)}*\frac{1}{1%2B{\frac{S*C*R1*Rpr}{Rpr%2BR1}}}
[H2]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{Rpr}{Rpr*(R1*Cpr*S%2B+1)%2BR1}
[H3]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{Rpr}{(Rpr%2BR1)}*\frac{1}{1%2B{\frac{S*C*R1*Rpr}{Rpr%2BR1}}}
[A1]: https://chart.apis.google.com/chart?cht=tx&chl=A=\frac{Rpr}{Rpr%2BR1}*\frac{1}{\sqrt{1%2B\frac{w*C*R1*Rpr}{(Rpr%2BR1)^2}}}=\frac{Rpr}{Rpr%2BR1}*\frac{1}{\sqrt{1%2Btan^2(\varphi)}} 
