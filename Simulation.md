# **Probe Simulation **: 

Nous avons simulé les signaux générés pour chacun des indices d'humidité, les indices ont ensuite été remplacés par la valeur de la résistance correspondante.
![RprCprValues](https://user-images.githubusercontent.com/54271069/81471277-4be99800-91f0-11ea-9f64-c147077d6bd9.PNG)



![SchématiqueSimul](https://user-images.githubusercontent.com/54271069/81471279-4c822e80-91f0-11ea-8925-ee6dfcbe8f98.PNG)



Résultats

Without scope : 

![CaptureWithoutScope](https://user-images.githubusercontent.com/54271069/81471280-4c822e80-91f0-11ea-836a-a047003ae2ca.PNG)


With Scope

![CaptureWithScope](https://user-images.githubusercontent.com/54271069/81471281-4d1ac500-91f0-11ea-9308-0cf2b5a4f93d.PNG)











# **Circuit Interface : **
![SchémaInterface](https://user-images.githubusercontent.com/54271069/81471681-15f9e300-91f3-11ea-86b5-bd660d53c14e.PNG)




Entrée du Circuit et mise en forme de Vin pour être utilisée par la sonde :

![CaptureOPamp+2](https://user-images.githubusercontent.com/54271069/80679853-00cbd880-8abe-11ea-8ada-56c21281d103.PNG)


Sortie avec plusieurs indices d'humidité mise en forme pour être lue par le convertisseur A/D :

![Vout](https://user-images.githubusercontent.com/54271069/81471684-172b1000-91f3-11ea-854b-8ed6487ca1e9.PNG)

On peut augmenter la valeur de R6 pour utiliser toute la plage de tension acceptée en entrée par le convertisseur (+-0.6V)
