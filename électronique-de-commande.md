8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

Sommaire:
1. [Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
1. [Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
1. [Télécommandes IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [Robot IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande#voiture-t%C3%A9l%C3%A9command%C3%A9e-par-ir)
1. [Convertisseur-de-tension](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)
1. [Développement-IA-en-python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)

# Commande du moteur

Le moteur doit tourner dans un sens ou l'autre en inversant les polarités avec un pont en H 

![image](https://user-images.githubusercontent.com/90700891/223055358-62f2739c-943d-4063-851b-ec3f4bc5370b.png)

essai de la fonction motorisation seule avec un pont en H économique du commerce L9110

![image](https://user-images.githubusercontent.com/90700891/193750407-729c8d7c-6ae4-4856-b8fd-47e33ec5174e.png)

Les roues tournent en avant puis en arrière à tour de role à vitesse réduite 

![image](https://user-images.githubusercontent.com/90700891/193762504-8f6aed67-665f-4a8e-aaa2-f5569b32144d.png)

vidéo [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/README.md)

code [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/test-l9110/test-l9110.ino)

Amusez vous avec votre pont en H à faire des convertisseurs de tension [ici](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)

# voiture télécommandée par IR

Amusez vous à réaliser une voiture télécommandée par IR [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/test-l9110/board-IR-servo/board-IR-servo.ino) en reliant une diode réceptrice à 20 centimes ou de récupération sur les broches 3.3 V, D6 et D8 sur la plaquette sans aucune soudure ( "breadbord" ). Amusez vous à ajouter une télécommande de récupération et vous pouvez même brancher un servomoteur sur D8, 0V et 5 V qui sera actionné par la télécommande voir [ici]( https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)

![image](https://user-images.githubusercontent.com/90700891/222950986-3b03ae5c-5f3d-4391-8cb1-619f3695bbcf.png)

Test de l'électronique de commande avec un petit robot économique avec un lecteur de télécommande IR recyclée

![image](https://user-images.githubusercontent.com/90700891/223051955-5c2647b9-89b8-4458-b907-fd23372ccdc6.png)

En branchant une prise USB sur le module esp, le lecteur fournit le code hexadécimal de la commande envoyée par n'importe quelle télécommande ; si le code de la télécommande est enregistrée, le robot actionne les moteurs ou un servo moteur !

# voiture télécommandée par wifi

Amusez vous à faire un Serveur Web pour commander votre voiture 

https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web
