ToDo :

ploter le schéma du filtre dans MATHLAB. 
Simulations LTSpice.
Mesures

Probe : 

![H]

![A]

![Arg]

![R]

Arg(H) = arctan(-wC*Rpr*R1/(Rpr+R1))

Rpr = -R1*tan(Arg(H)) / (wcR1+tan(Arg(H)))

[H]: https://chart.apis.google.com/chart?cht=tx&chl=H(s)=\frac{R_pr//X_cpr}{R_1%2BR_pr//X_cpr}=\frac{Rpr}{Rpr*(R1*Cpr*S%2B+1)%2BR1}=\frac{Rpr}{(Rpr%2BR1)}*\frac{1}{1%2B{\frac{S*C*R1*Rpr}{Rpr%2BR1}}}

[A]: https://chart.apis.google.com/chart?cht=tx&chl=A=\frac{Rpr}{Rpr%2BR1}*\frac{1}{\sqrt{1%2B\frac{w*C*R1*Rpr}{(Rpr%2BR1)^2}}}=\frac{Rpr}{Rpr%2BR1}*\frac{1}{\sqrt{1%2Btan^2(\varphi)}} 

[Arg]: https://chart.apis.google.com/chart?cht=tx&chl=Arg(H)=arctan(-\frac{wC*Rpr*R1}{Rpr%2BR1})

[R]: https://chart.apis.google.com/chart?cht=tx&chl=Rpr=-\frac{R1*tan(Arg(H))}{wcR1%2Btan(Arg(H))}


