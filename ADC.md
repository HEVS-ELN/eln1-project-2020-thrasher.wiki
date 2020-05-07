Pour simuler cette partie, nous avons utiliser le code qui nous était donné sur Cyberlearn.
Nous avons configuré plusieurs valeurs :
- Fréquence d'échantillonnage (SampleFreq) = 100kHz
- Nombre d'échantillons par mesure (OutputSmpls) = 32
- Tension d'entrée max convertible (Vmax) = 0.6V
- Fréquence de notre signal (SignalFreq) = 20kHz

![ADC](https://user-images.githubusercontent.com/62650386/81304525-723af680-907d-11ea-8218-2b72b9b06548.JPG)

Voici les signaux d'entrée du convertisseur, ils correspondes chacun à un état (très sec, sec, mouillé, etc)

Dans matlab nous avons ensuite fait une moyenne de nos mesure que l'on a stocké dans un tableau:
- 'Out => 0.050661, 0.023639, 0.023025, 0.015009, 0.002719'
- 'Out => 0.071725, 0.029291, 0.021244, 0.011742, 0.002652'
- 'Out => 0.056747, 0.030957, 0.019872, 0.013837, 0.003000'

Les résultats diffèrent un peu et c'est normal, notre convertisseur ne sera pas toujours synchronisé avec notre signal et notre simulation le prend en compte