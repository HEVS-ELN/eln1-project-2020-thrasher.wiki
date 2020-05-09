Insert development here

Tout d'abord, nous devons travailler sur la tension d'entrée. La tension fournie par la batterie n'est pas forcément symétrique. Pour la rendre symétrique nous avons utilisé un condensateur de 100nF en série.

Ensuite, la tension d'entrée doit être adaptée pour ne pas dépasser 250mV afin d'éviter de faire une életrolyse de l'eau ce qui fausserait les valeurs mesurées. Pour ceci nous avons fait un pont diviseur en entrée d'un ampli op suiveur.

![CaptureEntree](https://user-images.githubusercontent.com/54271069/81472219-d8975480-91f6-11ea-972a-62820d238503.PNG)

Les simulations correspondantes se trouvent dans la page dédiée aux simulations.
Attention, a cause du condensateur en entrée, il faut attendre 10ms pour que le système soit complètement stabilisé, donc pas de mesure avant 10ms.


Le convertisseur A/D réussit à lire des valeur différentielles jusqu'à +/- 0,6 V. Le signal sur la sonde est donc amplifié grâce à un amplificateur inverseur avec un gain de 2 pour avoir une plage de mesures plus grande.
Il a aussi fallu mettre un aplificateur suiveur entre la sonde et l'étage d'amplification pour assurer que les mesures ne soient pas influencées par l'étage de gain.

![CaptureSortie](https://user-images.githubusercontent.com/54271069/81472220-d8975480-91f6-11ea-9eff-6b238e0315a1.PNG)

