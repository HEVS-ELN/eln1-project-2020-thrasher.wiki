GPIO : 

Current at VSS+0.4 V, output set low, high drive, VDD>=1.7V	-> 3mA	    p.123

Current at VDD-0.4 V, output set high, high drive, VDD≥1.7V	-> 3mA	    p.124

Régulateur : 1.5uA, le régulateur va consommer 24h/24

AmpliOp : 100uA, consommateur 24h/24h

![CaptureSleep](https://user-images.githubusercontent.com/54271069/80682949-b4839700-8ac3-11ea-9e0e-4430b181f3ec.PNG)


![ConsommationBluetooth](https://user-images.githubusercontent.com/54271069/80682602-214a6180-8ac3-11ea-87c7-7b5d60724274.PNG)

Pour calculer la consommation du bluetooth, il faut utiliser la valeur de BLE event total charge : 


![A]


![CaptureCourantEntree](https://user-images.githubusercontent.com/54271069/80681228-894b7880-8ac0-11ea-8518-ca1b94b9a376.PNG)


[A]: https://chart.apis.google.com/chart?cht=tx&chl=I=\frac{BLE}{Tev}=\frac{19.97}{0.2}=99.85uA 
