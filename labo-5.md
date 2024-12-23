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

Pour cela, il suffit de créer une VM  Linux sur l'un des deux serveurs Proxmox en suivant les étapes du labo 1

Voici le lien du Labo1:

[labo1](Pour cela, il suffit de créer une VM  Linux sur l'un des deux serveurs Proxmox en suivant les étapes du labo 1)

## Installation docker et du conteneur libreNMS:
