---
title: Configuration commutateur Cisco
sidebar:
  hide: true
---

Mise en service d'un commutateur **Cisco Catalyst 1000 (`C1000-24T-4G-L`)**, configuration des VLANs, du SSH et du trunk vers le cœur de réseau.

## 1. Connexion série

### Minicom

Détection du port série USB attribué au câble console sur la machine Linux.

```bash
sudo dmesg | grep tty
```

Lancement de l'utilitaire de configuration de Minicom (port `/dev/ttyUSB0`, débit `9600 8N1`, sans contrôle de flux matériel ni logiciel), puis enregistrement du profil sous le nom `SWTcisco`.

```bash
sudo minicom -s
```

Ouverture de la session console vers le commutateur avec le profil enregistré.

```bash
minicom SWTcisco
```

### Putty

Sur votre ordinateur lancer/installer <a href="https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html" target="_blank" rel="noopener noreferrer">Putty</a> avec la configuration suivante :

- Sélectionnez **le port COM choisi en 1**,
- Un débit de **9600 bit/s**
- **8 bits** de données
- **Pas de parité**
- **1 bit** de stop

## 2. Remise à zéro et identification du switch

Passage en mode privilégié et effacement de la configuration enregistrée au démarrage (`startup-config`).

```text
Switch>enable
Switch#write erase
```

Passage en mode privilégié (`en`) et affichage de la liste des VLANs existants.

```text
Switch>en
Switch#show vlan brief
```

Suppression du fichier `vlan.dat` de la mémoire flash pour effacer les VLANs personnalisés.

```text
Switch#delete flash:vlan.dat
```

Redémarrage du commutateur pour repartir sur une configuration vierge.

```text
Switch#reload
```

Affichage des informations matérielles (modèle `C1000-24T-4G-L`, 28 ports) et de la version d'IOS (`c1000-universalk9-mz.152-7.E6`).

```text
Switch#show version
```

## 3. Configuration de base

### Nom d'hôte

Passage en mode de configuration globale et attribution du nom `SW1` au commutateur.

```text
Switch>enable
Switch#configure terminal
Switch(config)#hostname SW1
```

### Mots de passe et chiffrement

Définition du mot de passe d'accès console (`cisco`), activation de la demande de mot de passe et retour au mode utilisateur.

```text
SW1(config)#line console 0
SW1(config-line)#password cisco
SW1(config-line)#login
SW1(config-line)#exit
SW1(config)#exit
SW1#exit
```

Définition d'un mot de passe chiffré (`class`) pour l'accès au mode privilégié (`#`, par opposition au mode utilisateur `>`).

```text
SW1>enable
SW1#configure terminal
SW1(config)#enable secret class
SW1(config)#exit
```

Affichage de la configuration active en mémoire vive.

```text
SW1#show running-config
```

Activation de l'obfuscation (chiffrement de type 7) des mots de passe stockés en clair dans la configuration.

```text
SW1(config)#service password-encryption
```

### Adresse IP temporaire et test de connectivité

Configuration et activation de l'adresse IP d'administration temporaire sur l'interface virtuelle `VLAN 1`.

```text
SW1#configure terminal
SW1(config)#interface vlan 1
SW1(config-if)#ip address 10.119.1.110 255.255.255.0
SW1(config-if)#no shutdown
SW1(config-if)#end
```

Vérification synthétique de l'état et de l'adresse IP des interfaces du commutateur.

```text
SW1#show ip interface brief
```

Sauvegarde de la configuration courante dans la mémoire de démarrage.

```text
SW1#copy running-config startup-config
```

## 4. Mise à jour de l'IOS par HTTP

Lancement d'un serveur HTTP Python sur le port `8000` (toutes interfaces) depuis le dossier contenant l'archive IOS sur le PC Linux.

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

Téléchargement et installation de la nouvelle image IOS depuis le commutateur, avec conservation de l'ancienne version en secours (`/leave-old-sw`).

```text
SW1#archive download-sw /leave-old-sw [http://10.119.1.89:8000/c1000-universalk9-tar.152-7.E14.tar](http://10.119.1.89:8000/c1000-universalk9-tar.152-7.E14.tar)
```

Sauvegarde de la configuration avant le redémarrage.

```text
SW1#copy running-config startup-config
```

Redémarrage du commutateur pour charger la nouvelle version de l'IOS.

```text
Switch#reload
```

## 5. Activation de SSH

Vérification de l'état initial du service SSH sur le switch.

```text
SW1#show ip ssh
```

Définition du nom de domaine IP requis pour la génération des clés cryptographiques.

```text
SW1#configure terminal
SW1(config)#ip domain name tp.local
```

Nommage et génération d'une paire de clés RSA de 2048 bits dédiée à SSH.

```text
SW1(config)#ip ssh rsa keypair-name SSH-2048
SW1(config)#crypto key generate rsa general-keys label SSH-2048 modulus 2048
```

Activation forcée de SSH version 2 et retour en mode privilégié.

```text
SW1(config)#ip ssh version 2
SW1(config)#end
```

Vérification de l'activation du serveur SSH en version 2.

```text
SW1#show ip ssh
```

Création d'un compte administrateur local avec niveau de privilège maximal (`15`) et mot de passe haché (`secret`).

```text
SW1#configure terminal
SW1(config)#username admin privilege 15 secret catalyst
SW1(config)#end
```

Configuration des lignes virtuelles (`VTY 0` à `15`) pour l'authentification via la base locale et restriction des connexions entrantes à SSH.

```text
SW1#configure terminal
SW1(config)#line vty 0 15
SW1(config-line)#login local
SW1(config-line)#transport input ssh
SW1(config-line)#exit
SW1(config)#end
```

Test de connexion SSH au switch depuis le PC Linux.

```bash
ssh admin@10.119.1.110
```

## 6. Configuration des VLANs et des accès distants

### VLAN d'administration (`AdminRx`)

Création du VLAN `10` et attribution du nom `AdminRx`.

```text
SW1#conf terminal
SW1(config)#vlan 10
SW1(config-vlan)#name AdminRx
SW1(config-vlan)#exit
```

Passage des ports `1` à `24` en mode accès, affectation au VLAN `10` et vérification du résultat.

```text
SW1(config)#interface range GigabitEthernet 1/0/1-24
SW1(config-if-range)#switchport mode access
SW1(config-if-range)#switchport access vlan 10
SW1(config-if-range)#exit
SW1(config)#exit
SW1#show vlan brief
```

Attribution de l'adresse IP d'administration définitive sur l'interface virtuelle `VLAN 10` et affichage de la configuration courante (`show run`, forme abrégée de `show running-config`).

```text
SW1#conf terminal
SW1(config)#interface vlan 10
SW1(config-if)#ip address 172.23.8.51 255.255.255.192
SW1(config-if)#no shutdown
SW1(config-if)#exit
SW1(config)#exit
SW1#show run
```

*(Spécifique aux commutateurs Catalyst série 1000)* Application de la liste de contrôle d'accès `8` sur les lignes VTY (VRF incluses) et autorisation de tous les protocoles de transport entrants.

```text
SW1#conf t
SW1(config)#line vty 0 15
SW1(config-line)#access-class 8 in vrf-also
SW1(config-line)#transport input all
SW1(config-line)#exit
SW1(config)#exit
```

### Création et affectation des autres VLANs

Vérification de la création et de l'état actif des VLANs `20` à `90` (même principe que `vlan 10` / `name AdminRx`).

```text
SW1#show vlan brief
```

Affectation des ports par paires à chaque VLAN (exemple du VLAN `20` sur les ports `3` et `4`) et vérification de la répartition complète.

```text
SW1(config)#interface range GigabitEthernet 1/0/3-4
SW1(config-if-range)#switchport mode access
SW1(config-if-range)#switchport access vlan 20
SW1(config-if-range)#exit
SW1(config)#exit
SW1#show vlan brief
```

## 7. Agrégation de VLANs (Trunk)

Passage en mode trunk (agrégation 802.1Q, jusqu'à $2^{12} = 4096$ identifiants de VLAN) et activation du port `24`.

```text
Switch(config)#interface g 1/0/24
Switch(config-if)#switchport mode trunk
Switch(config-if)#no shutdown
```

Ajout des VLANs autorisés sur la liaison trunk et contrôle de l'état des trunks actifs.

```text
Switch(config-if)#switchport trunk allowed vlan add 70,50,60,40
Switch#show interfaces trunk
```

## 9. VoIP

Configuration de base de la VoIP via l'interface web du téléphone **Enterprise IP Phone SIP-T41
