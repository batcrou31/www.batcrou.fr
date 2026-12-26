---
title: "TightVNC sur un environnement de bureau Xfce"
sidebar:
  hide: true
---

![](/images/debian/cover-vnc-xfce.png)

## Prérequis

- Un **système Debian** avec un <a href="https://www.xfce.org/" target="_blank" rel="noopener noreferrer">environnement de bureau Xfce</a>
- Une **connexion SSH**

## Installation

### Installation des paquets
Mises à jour/installation des paquets de TigerVNC :
``` bash
sudo apt install tightvncserver autocutsel dbus-x11 -y
```

![](/images/debian/tiger_vnc/VNC-1.PNG)

## Configuration
### Définition d'un mot de passe VNC
Maintenant il faut définir un mot de passe de connexion pour TightVNC avec la commande suivante :
``` bash
vncpasswd
```

> [!NOTE]
> Le maximum est de 8 caractères, il est également possible de définir un mot de passe pour l'affichage en lecture seule.

![](/images/debian/tiger_vnc/VNC-2.PNG)

### Configuration du lancement de Xfce dans TightVNC
Création/édition du fichier `xstartup` :
``` bash
mkdir -p ~/.vnc
nano ~/.vnc/xstartup
```
Contenu du fichier `xstartup` :

``` Bash {filename="/.vnc/xstartup"}
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
autocutsel -fork
startxfce4 &
```
Puis il faut rendre le fichier exécutable :

``` bash
chmod +x ~/.vnc/xstartup
```

### Test du serveur
Toujours dans le terminal, entrez la commande suivante :
``` bash
tightvncserver :1 -geometry 1920x1080
```

> [!NOTE]+ Note
> Commande pour vérifier l'état du service :
>
> - L'argument `:1` correspond au port `5901` (**:1 = 5900+1**, **:2 = 5900+2**, etc...)
> - L'argument (optionnel) `-geometry` permet de modifier la résolution de l'écran. 

Dans le client VNC de votre choix, entrez l'adresse IP ainsi que l'identifiant (Nom de la machine par exemple).  

Exemple avec [RealVNC Viewer](https://www.realvnc.com/fr/connect/download/viewer/) :

![](/images/debian/tiger_vnc/VNC-3.PNG)

Accepter le message d'avertissement :

![](/images/debian/tiger_vnc/VNC-4.PNG)

> [!WARNING]+ Attention
> VNC n'est pas chiffré par défaut, pour un accès distant via internet vous pouvez utiliser un VPN ou mettre en place un bastion comme [Apache Guacamole](https://guacamole.apache.org/)

Puis, entrez le mot de passe créé précédemment :

![](/images/debian/tiger_vnc/VNC-5.PNG)

Résultat dans VNC Viewer : 

![](/images/debian/tiger_vnc/VNC-7.PNG)

La commande suivante est pour arrêter le server VNC :
``` bash
tightvncserver -kill :1
```

### Création du service avec systemd
Création du fichier `/etc/systemd/system/vncserver@.service`
``` bash
sudo nano /etc/systemd/system/vncserver@.service
```
Contenu du fichier `vncserver@.service` :
``` ini
[Unit]
Description=TigthVNC Service Unit

[Service]
Type=forking
ExecStart=/usr/local/bin/vncserver start
ExecStop=/usr/local/bin/vncserver stop
ExecReload=/usr/local/bin/vncserver restart
User=baptiste

[Install]
WantedBy=multi-user.target
```

> [!NOTE]
> Pensez à remplacer la ligne `User` par l'utilisateur de la session VNC
    
Activation/démarrage du service créé précédemment

```
systemctl daemon-reload
systemctl enable vncserver.service
systemctl start vncserver.service
```
