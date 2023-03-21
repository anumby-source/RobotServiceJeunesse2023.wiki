Welcome to the RobotServiceJeunesse2023 wiki!

8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) et [anumby](https://www.anumby.org/lanumby-anime-une-seance-robotik-a-lespace-jeunesse/)

Sommaire:

1. [Kit de montage 2023](#kit)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Robot vocal](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Serveur Web en micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
1. [Tableau de correspondance GPIO](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Tableau-de-correspondance-GPIO-pour-esp-NodeMCU)
1. [Projet Anumby](https://github.com/anumby-source/developpement-voiture/wiki#developpement-voiture)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Développement Python sur K210](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

***
anumby : [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [jouets](https://github.com/anumby-source/jouets/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) arnaudrco : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [visio](https://github.com/arnaudrco/visio/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) Ateliers Numériques : [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/)

Réalisation d'une voiture ANUMBY en projet pour l'atelier Service Jeunesse 2023

# kit
Nous proposons de créer une voiture robot doté d'une caméra, d'un module esp32 et d'un capteur ultrason/barrière optique
Nous prenons une version compacte du kit 2022 pour que le robot puisse facilement tourner sa camera autour de son axe

![image](https://user-images.githubusercontent.com/90700891/193306282-7f4324c8-f2c7-4763-8538-20a160733d8a.png)

Pour électronique de commande [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)

![image](https://user-images.githubusercontent.com/90700891/193418629-ac9e0daf-b3d5-40e9-8849-87d149a9da8d.png)

Les moteurs sont reliés à un circuit de commande L298 

![image](https://user-images.githubusercontent.com/90700891/193419104-ba2dc88b-b7e5-46e2-a937-6afae31e6b9d.png)

Le circuit de commande L293D gère 2 moteurs en bi directionnel ou 4 en mono directionnel [ici](https://www.ti.com/product/L293D)

![image](https://user-images.githubusercontent.com/90700891/193445089-61a1cd74-bb84-49ed-a60d-8b6d8057874e.png)

Dans cet exemple, la camera est installée sur un support cardan https://tech-fr.netlify.app/articles/fr523174/index.html

![image](https://user-images.githubusercontent.com/90700891/196150957-eb4dcbbb-5007-4d33-89ef-3764586ba48f.png)

la visualisation de la sortie vidéo est sur PC ou smartphone avec un navigateur 

![image](https://user-images.githubusercontent.com/90700891/193419037-e7e37247-a3c7-4c8d-b536-3192e858842d.png)

Open source [ici](https://github.com/longpth/ESP32-CAM-ObjectDetection)

![image](https://user-images.githubusercontent.com/90700891/193448212-30adba1c-21c6-4afa-8232-feb08113a084.png)

Présentation de Chris sur l'apprentissage neuronal

https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/Pr%C3%A9senations/Apprentissage%20neuronal.pdf

Ateliers [Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)





