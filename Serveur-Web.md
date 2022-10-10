Amusez vous à faire un serveur pour commander une voiture en créant un point d’accès 

SSID : RCO

Mot de passe : 12345678

# 2 boutons 

![image](https://user-images.githubusercontent.com/90700891/194747389-068afe59-3f59-42d5-85e5-a35de53cd9e3.png)

code disponible [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/serveur-web.py)

# 4 boutons 

Amusez vous à faire une commande à 4 boutons 

![image](https://user-images.githubusercontent.com/90700891/194748161-1cefc6f6-1e8f-4ed8-8e3b-53dfd193ed74.png)

code disponible [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/boot.py)

# serveur connecté à une box

Vous êtes près d'une box ou d'une connexion wifi connue dont vous avez le mot de passe ? amusez vous à enregistrer votre objet connecté comme une station (STA_IF) 

    ssid = 'REPLACE_WITH_YOUR_SSID'
    password = 'REPLACE_WITH_YOUR_PASSWORD'
    station = network.WLAN(network.STA_IF)
    station.active(True)
    station.connect(ssid, password)

Allez plus loin avec [CROUS micropython](https://github.com/arnaudrco/CROUS-micro-python/wiki)