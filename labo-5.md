TP réalisé par Jerome, Florian et Tony.


# Prérequis 
Pour réaliser ce labo numéro 5, il faut avoir votre infrastructure Proxmox fonctionnelle avec vos deux serveurs Proxmox sur lesquels vous pouvez déployer des VM dessus qui ont accès à internet, car nous allons déployer le moniteur sur l'un des deux.

# LibreNMS

Pour déployer libre NMS de plusieurs façons possibles : 
- Soit en installant les packages sur une VM Linux directement.
- Soit en déployant un conteneur Docker libresNMS sur la machine Linux.
- Soit en l'installant directement sur votre promo.

Ici, nous allons vous montrer la méthode avec un conteneur Docker.

# Installation
## Créer une VM Linux:

Pour cela, il suffit de créer une VM comme au labo 1.
Ici j'ai utilisé une VM Centos avec interface graphique pour avoir plus facile pour la suite du TP.
Voila les choses qui on changer comparé au labo 1

![Sans titre](https://github.com/user-attachments/assets/5e6be46b-63c8-44f7-af92-72f751f8c494)
Utiliser un ISO Centos 9.
![Sans titre 2](https://github.com/user-attachments/assets/7363a80f-0790-4476-8922-72c44896dbf9)
Le stockage se fait dans VMS depuis la création du cluster.
![Sans titre 3](https://github.com/user-attachments/assets/aa5ee167-f88c-485b-aac1-f920c27b8cd5)

## Installation docker et du conteneur libreNMS:
Installer docker et docker-compose:

Mettez à jour les dépendances 
```
sudo apt update
```
Configurer le référentiel RPM (référentiel docker) avant d'installer docker
```
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

Installe les packages Docker:
```
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Démarre Docker engine:
```
sudo systemctl enable --now docker
```

Puis créer un dossier 'librenms' et télécharger le docker compose:
(Indication venant de la documentation LibresNMS: [Pour Docker](https://docs.librenms.org/Installation/Docker/))

```
mkdir librenms
cd librenms
wget https://github.com/librenms/docker/archive/refs/heads/master.zip
unzip master.zip
cd docker-master/examples/compose
```
Changer le mot de passe de la DB dans '.env':

![mot de passe](https://github.com/user-attachments/assets/83820637-1429-4484-9b63-ed03a88db5b9)

Activer le docker compose:

```
sudo docker compose -f compose.yml up -d
```

## Configurer LibreNMS:

Depuis un navigateur qui a accès à internet, connectez-vous en http à votre libresNMS avec.

En local:

```
http://localhost:8000
```

Depuis une autre machine :

```
http://IP_VM:8000
```

Une fois sur l'interface web, créez un compte et connectez-vous et vous verrez normalement ceci quand vous irez dans l'onglet dashboard.

![board](https://github.com/user-attachments/assets/f9ec2898-4215-4c73-a9a2-56074719c44a)



### Du côté de votre serveur Proxmox, installez aussi LibreNMS via sa console.

installé SNMP
```
sudo apt update
sudo apt install snmpd

```
modifier les lignes suivante dans "/etc/snmp/snmpd.conf":

```
agentAddress udp:161
sysLocation "Nom Server"
sysContact email_admin
```

Relancer SNMP:

```
sudo systemctl restart snmpd
sudo systemctl enable snmpd

```
Vous pouvez verifiez que ca fonctionne bien avec cette commande:

```
snmpwalk -v2c -c public localhost

```
Si ca fonction bien elle vous retourne des information comme dans l'image suivante.

![last](https://github.com/user-attachments/assets/ce540366-7f85-4ed5-acce-623817600413)

### De retour coté http:

Aller dans ajouter un nouveau device (Device => add Device)

![device](https://github.com/user-attachments/assets/ad8f1920-f58e-4ded-9adf-9d8f09b7e06a)

Normalement le Server est bien ajouter aux devices

![Sans titre 4](https://github.com/user-attachments/assets/c8b2e827-47ee-4448-b3e5-def2abfce754)


# Synthèse des concepts liés SNMP:

## OID et MIB ?
## Authentification et community  
## Les apports de SNMPv3
## SNMP Traps