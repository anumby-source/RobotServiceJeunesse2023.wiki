Tableau de correspondance entre les pins (GPIO) et les entrées/sorties Dxx pour les modules esp (NodeMCU)

![image](https://user-images.githubusercontent.com/90700891/194748423-3dbd5bb4-2053-44f8-9af2-91dd3388d6a7.png)

Les modules NodeMCU sont livrés avec un interpréteur en langage Lua qui utilise une notation Dxx pour remplacer les GPIOs sur arduino. Cela a un avantage : éviter d'utiliser GPIO0 qui va servir à écrire dans la mémoire programmable si l'état est à zéro au moment d'un reset, éviter d'utiliser RX et TX pris par la communication sur port USB etc..
