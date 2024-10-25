# Installation de Proxmox  

1. Installer avec Install Proxmox VE (Graphical)  
![image](https://github.com/user-attachments/assets/0f5e8520-b384-458b-98ae-6237dafea87b)
  

2. Accepter la licence  
 
![image](https://github.com/user-attachments/assets/2abc5e8b-217e-4a6c-b753-3f99b6dea2af)


3. Sélectionner le bon disque dur  
![image](https://github.com/user-attachments/assets/e183bc97-f610-4b3e-8be1-40c0b7400302)
  

4. Choisissez une localisation et un fuseau horaire cohérent  
![image](https://github.com/user-attachments/assets/1776d343-ee6b-42d8-807d-fa98ff6bf086)
  

5.  Choissisez un mot de passe sécurisé  

![image](https://github.com/user-attachments/assets/3c8bca3e-eaf2-48f1-b2b1-05ae544af377)
  

6. Configuration réseau:  
- Hostname (FQDN) est hyp-stu-121.ephec.lab  
- Ip Adress (CIDR) est 192.16.0.12 /24  
- La Gateway est 192.16.0.1  
- Le DNS Server est 1.1.1.1  
![image](https://github.com/user-attachments/assets/49217fd3-20d6-4f6e-8163-db5cd2d2f3ad)  

7. Cliquez sur install pour finir l'installation  

![image](https://github.com/user-attachments/assets/8f0a7705-220a-4063-8417-cd4cf17c607e)


# Connexion au jump depuis le réseau de l'EPHEC  

Faites une connexion à distance directement sur une machine dans le LAN du labo  
![image](https://github.com/user-attachments/assets/63dfbea5-d7e2-4e4b-90c5-fea425b15627)  
![image](https://github.com/user-attachments/assets/977ce8b0-367d-4dc7-8c03-3579790a6314)

Vous devriez arriver sur cette page :  
![image](https://github.com/user-attachments/assets/1a53526b-2e08-4772-910c-be8864f8dc50)  
- Username : stu12  
- Password : Test1234  

Allez sur votre navigateur depuis cette même page et tappez 192.16.0.12 dans votre barre de recherche navigateur. Vous devriez arrivez sur cette page de connexion.    
- Utilisateur : root    
- Mot de passe : Test1234  
![image](https://github.com/user-attachments/assets/52f58e24-2880-4730-8468-8481784160de)

  


 






# Création VM

Cliquez sur le bouton "Create VM" situé en haut à droite de l'interface ou faites un clic droit sur le nœud de votre hyperviseur et sélectionnez "Create VM".
> La fenêtre de création de la VM s’ouvre et vous demandera de renseigner plusieurs informations: 
![ ](https://github.com/user-attachments/assets/d4597faf-25a5-4168-bf1b-ab00b5a4cff6)

Configuration initiale, nom de la VM : Entrez un nom distinct pour chaque machine virtuelle, comme VM1, VM2 ou VM3.
![Sans titre 6](https://github.com/user-attachments/assets/acf99380-c4b4-4e67-88c0-4833fffca91f)

Dans l’onglet "OS", sélectionnez l’ISO de Debian qu'on a précédemment téléchargé dans la section ISO Images de l’hyperviseur. Ce fichier ISO sera utilisé pour installer Debian sur chaque VM.
![Sans titre 7](https://github.com/user-attachments/assets/2f9d739d-24d9-4a8b-bb29-fcfd8fd60268)

Dans la section "Hard Disk", spécifiez 4 Go comme taille de stockage pour chaque machine virtuelle.
![Sans titre 8](https://github.com/user-attachments/assets/d79cbb90-667d-4dcd-9319-dbc54f4d38ac)

Dans l'onglet "Network", vous définirez les bridges auxquels la VM sera connectée : 
* VM1 : Sélectionnez bridge1.
* VM2 : Sélectionnez bridge2.
![Sans titre 9](https://github.com/user-attachments/assets/b801e667-04e9-4f14-a77e-007babff614d)

![Sans titre 10](https://github.com/user-attachments/assets/e8fdeff9-0605-4f45-a89c-08aa9e03403f)

VM3 : Sélectionnez bridge1 pour la première interface. Une fois la VM créée,
> ajoutez une seconde interface connectée à bridge2 en allant dans Hardware > Add > Network Device.
![Sans titre 12](https://github.com/user-attachments/assets/6f1db33d-6e34-469f-adb1-2326e17bf7b7)

![Sans titre 13](https://github.com/user-attachments/assets/90b5f74c-4eaf-4eee-a11b-7c47a11709b0)

Avec cette configuration, VM1 pourra communiquer avec VM2 via VM3, qui fera office de passerelle entre bridge1 et bridge2.

# Configuration VM

Démarrage de la VM et sélection de l’installation graphique
Lancez la VM via Proxmox et sélectionnez Installation graphique dans le menu de démarrage de Debian,
 après ça sélectionnez la langue (ex : Français) et le pays (ex : Belgique). Ces choix définissent la langue par défaut et le fuseau horaire du système.

![Xnip2024-10-24_17-30-14](https://github.com/user-attachments/assets/23554c51-8de7-4464-bfc2-fd3dd51ec317)

Configuration réseau : 
Configurez le réseau manuellement.
Adresse IP et masque : Entrez l’adresse IP et le masque de sous-réseau pour chaque VM : 

![début](https://github.com/user-attachments/assets/b5d0298c-44d6-4671-ba05-56bdc27d3fe9)

![Xnip2024-10-24_17-34-24](https://github.com/user-attachments/assets/c902b0a4-80c4-45fe-a2ec-ccbe61e4edaa)

DNS : Utilisez le DNS de Google 8.8.8.8.

![Xnip2024-10-24_17-34-56](https://github.com/user-attachments/assets/4da87b60-19b6-460c-8a15-24657cb86908)
Attribuez un nom correspondant à chaque VM
![Xnip2024-10-24_17-36-16](https://github.com/user-attachments/assets/c903c783-9e1a-4ac2-b8d5-5a2730e7559d)

Utilisez formation.lab comme nom de domaine.
![Xnip2024-10-24_17-36-34](https://github.com/user-attachments/assets/6e862cf1-ec19-44db-9e05-77dd289e8e46)

Définissez un mot de passe root sécurisé.
![Xnip2024-10-24_17-37-00](https://github.com/user-attachments/assets/6e80283a-9df5-4c67-a461-fa3704fd055f)

Partitionnement du disque :
* Choisissez le partitionnement assisté pour utiliser l’intégralité du disque alloué à la VM. Optez pour une partition unique pour simplifier la configuration.

![Xnip2024-10-24_17-37-44](https://github.com/user-attachments/assets/692ec913-a701-405a-a8d5-deccccbf7c7b)

![Xnip2024-10-24_17-39-00](https://github.com/user-attachments/assets/2b2eb3fc-8956-4fb7-9236-94a1eb5cae9a)
Sélectionnez non afin de pouvoir continuer, nous n'avons pas d'autres support d'installation. Appuyer sur oui vous renverra à cette étape indéfiniment.
![Xnip2024-10-24_17-43-00](https://github.com/user-attachments/assets/b82f5c1b-b2a8-42b3-94da-a1a04f0f9547)

![Xnip2024-10-24_17-43-32](https://github.com/user-attachments/assets/c1705a1a-9b76-42da-a163-70d30c223b75)

![Xnip2024-10-24_17-43-52](https://github.com/user-attachments/assets/7bd0d6b8-90e7-4e6d-96e4-7ec22e1331af)
Pas de mandataire pour le moment donc laissez vide
![Xnip2024-10-24_17-44-05](https://github.com/user-attachments/assets/c2e954b3-3816-4150-aaf6-e9e23f457478)

![Xnip2024-10-24_17-45-27](https://github.com/user-attachments/assets/7698ebdf-8403-490f-816a-51390749bfa0)
Sélection des logiciels,
installez les logiciels nécessaires pour la VM
![Xnip2024-10-24_17-45-47](https://github.com/user-attachments/assets/ccd496fc-a16d-4bc5-a3e5-991e0e7db114)
Installez GRUB, le programme de démarrage, sur le disque principal pour permettre à la VM de démarrer Debian correctement.
![Xnip2024-10-24_17-47-12](https://github.com/user-attachments/assets/f421d64e-8a2a-4b08-8d12-58f17a0d119e)
![Xnip2024-10-24_17-47-25](https://github.com/user-attachments/assets/3f2d4769-c498-4f55-b89b-5368fef6888b)

Une fois GRUB installé, redémarrez pour appliquer les configurations. L’installation est alors terminée, et la VM est prête à l’emploi.

# Configuration des VM (et router)

Vous pouvez redémarrer les VM.
Il faut configurer la VM3 qui sera le routeur entre internet, la VM1 et VM2.

Tapé la commande pour modifier le fichier d'interfaces. 

"nano /etc/network/interfaces"

Et ajouter la configuration pour les deux autres réseaux comme ci-dessous

![Sans titre](https://github.com/user-attachments/assets/4d5c4705-b610-43a6-96b9-d4ec1ec981b8)


Ensuite pour redémarrer la configuration après l'avoir modifiée tapée.

"systemctl restart networking"

Ensuite pour activer le routage, ouvre le fichier de conf comme celui-ci

"nano /etc/sysctl.conf"

Et ajouter la ligne suivante dedans.

"net.ipv4.ip_forward = 1"

Appliquer les changements avec la commandes suivante

"sysctl -p"

Apres ça normalement notre VM3 fonctionne bien comme un routeur et les VM peuvent se ping en passant par le routeur.

On peut ping la VM2 avec la VM1
![Sans titre 7](https://github.com/user-attachments/assets/42ba79f0-0ded-466d-a223-af0b4a6285b4)

Et on peut ping la VM1 avec la VM2
![Sans titre 8](https://github.com/user-attachments/assets/4aed901f-3fa7-4b10-abff-11595aa425af)

Et normalement notre VM3(router) peux ping les autres VM et internet directement.
![Sans titre 9](https://github.com/user-attachments/assets/09fa7798-8a6b-4254-8e14-1794d793036a)

