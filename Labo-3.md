Dans ce laboratoire, nous allons créer deux nouvelles VM Windows. Une VM Windows serveur qui aura comme rôle (DNS, DHCP, Active Directory Domain Service et File Sharing). Et aussi une VM Windows client.

# Avant de commencer le labo:

Supprimé les stockages ZFS sur les hyperviseurs

![1](https://github.com/user-attachments/assets/0068e627-f6ac-406b-b22a-dd5bec05ce29)

Créer un nouveau répertoire sur chaque hyperviseur.

![2](https://github.com/user-attachments/assets/c49e5521-5330-4a1a-8a29-9bfc22e61d66)

Créer aussi un répertoire au niveau du data center avec les réglages suivants (image ci-dessous)

![3](https://github.com/user-attachments/assets/b3c7de14-d760-4906-9fed-909a38f39ba9)



# Création du Windows Server:

Créer une nouvelle VM pour le windows server.

![4](https://github.com/user-attachments/assets/043a933e-b217-4408-ac86-35fd9670dc0b)

Prenez comme image ISO l'image de Windows Server préalablement installée dans les ISO.
Ajouter aussi des pilotes "l'iso des pilotes virtio" préalablement téléchargé.

Voilà les ISO de Windows Server: [lien](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US) 

Voilà les l'iso des pilotes virtio: [lien](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

![5](https://github.com/user-attachments/assets/b5e172f1-f9f3-498b-adf1-96691ac7c193)

Mettez les configurations suivantes pour le système avec les répertoires créés précédemment.

![6](https://github.com/user-attachments/assets/f82e481e-74c2-424e-8b6a-0e3b5d5408c6)

Maximum 50 Go pour la VM

![7](https://github.com/user-attachments/assets/a28d0717-cd49-4044-89f9-f05073220d8e)

![8](https://github.com/user-attachments/assets/ed402c90-3a7e-40f7-9055-6397bfe57ab5)

Pour le réseau, choisissez le réseau "LAN".

![9](https://github.com/user-attachments/assets/8807797b-8294-4aab-8201-a1d35ece3de3)

Confirmer la création de la VM.

![10](https://github.com/user-attachments/assets/828193bc-fba8-4c2e-8862-4ccf983badc1)

![11](https://github.com/user-attachments/assets/297f1bdc-2369-4444-9de4-1a327ce8f52f)

# Configurer l'installation de la VM Windows:

![Sans titre](https://github.com/user-attachments/assets/c571721f-9e00-4a63-af5d-b6ec65e1cb37)

![Sans titre 2](https://github.com/user-attachments/assets/44ce659a-c9dc-4b0c-b390-fdb3dbd99871)

![Sans titre 3](https://github.com/user-attachments/assets/1a7d6e4f-5d31-45a9-b082-5cbf0ff8c3db)

![Sans titre 4](https://github.com/user-attachments/assets/f36e3222-d36d-4a15-ae84-05b131dd875d)

![Sans titre 5](https://github.com/user-attachments/assets/d4528b5b-9e61-4f1b-8759-469bc6bfa892)

![Sans titre 6](https://github.com/user-attachments/assets/0647b28e-55cc-429c-8840-c2b57346056a)

![Sans titre 7](https://github.com/user-attachments/assets/33a4160e-9e47-47db-a30b-485e43e9a51c)

# Configurer la VM Windows :

Vous pouvez maintenant lancer la VM Windows
NB : si vous n'arrivez pas à afficher le champ de connexion avec "Crlt+Alt+Delete" il y a un bouton prévu pour ça, voir image ci-dessous.

![Sans titre](https://github.com/user-attachments/assets/01752eb3-2133-4241-96b4-46c7108b5ab8)

On doit maintenant installer la carte réseau pour pouvoir donner une IP statique au serveur. Pour ça, on va sur le disque "virtio-win..." qu'on a installé quand on a créé la VM. On lance l'installation de "virtio-win-gt-x64".

![Sans titre 2](https://github.com/user-attachments/assets/74183d15-4481-4395-8785-43a2471e8fe0)

On peut l'aisser les configurations par défaut et cliquer sur next jusqu'à la fin. Puis on peut finir l'installation

![Sans titre 3](https://github.com/user-attachments/assets/403cfc56-ea35-48b4-bc90-3bfadd60aef3)

Maintenant, on peut voir que le champ "Ethernet" a été ajouté. On peut donc configurer une IP statique sur notre serveur.

(On peut aussi modifier le nom de la machine en cliquant sur "computer name" et mettre le bon fuseau horaire en cliquant sur "Time zone".)

Cliquer pour mettre une IP
![Sans titre 4](https://github.com/user-attachments/assets/5c836e04-e88d-451c-9058-26946c152d56)
![Sans titre 5](https://github.com/user-attachments/assets/7a7c5fb2-4c61-4384-9b5d-da7d776bf23c)
![Sans titre 6](https://github.com/user-attachments/assets/84d79b6e-863f-483b-92e1-81a4e8200e42)


Choisissez la version IPv4

![Sans titre 7](https://github.com/user-attachments/assets/55a45c33-560f-49d1-9a94-733b09be5855)
![Sans titre 8](https://github.com/user-attachments/assets/897a46f9-9f5e-4a2f-986e-9768a28884c1)
Pour la VM client la configuration s'arrête ici.

# Installation des services:
On va ajouter des features a notre serveur.
On peut laisser la configuration de base et cliquer sur next jusqu'a "Server Roles"
![Sans titre 9](https://github.com/user-attachments/assets/50ea4aa1-af3d-40b9-8bf8-56afd5b04722)
![Sans titre 10](https://github.com/user-attachments/assets/262ee46f-7eb7-4c4e-a0ca-ef59b1785c8f)
![Sans titre 11](https://github.com/user-attachments/assets/78bbe3ec-4596-41f7-9b9b-9a65309c0c58)
On peut ajouter on peux cocher les features que l'on veut ajouter a notre serveur dans notre cas ici vous pouvez cocher:
* DNS server
* DHCP server
* Active Directory Domain Service

Puis faire next jusqu'a l'instalation des features.
![Sans titre 12](https://github.com/user-attachments/assets/cfc097a3-1b85-4a47-88ce-fdcf095324bf)
![Sans titre 13](https://github.com/user-attachments/assets/29446cc6-ecfb-4d84-8c25-99ddbcd4cb4a)
Apres ceci on peut voir un signal attention apparaitre en haut de notre page de management de server. 

Quand on clique dessu on peut voir qu'on peut promouvoir notre domaine controller, c'est ce qu'on va faire.
![Sans titre 14](https://github.com/user-attachments/assets/c1d592f0-9e80-4ccf-bdeb-d405e985c85f)

On peut donner le nom de domaine que l'on a prevu pour notre réseau dans notre cas "formation.lab" et ensuite on peut laisser les paramètres par de base jusqu'a l'instalation.
![Sans titre 15](https://github.com/user-attachments/assets/746bbcd1-7d9f-450c-853d-6319f94b31af)
![Sans titre 16](https://github.com/user-attachments/assets/7e27f0ca-f94f-40c8-913d-1f815ee18a9b)
Apres ceci on nous propose de redémarer la machine c'est ce que l'on va faire et ensuite une fois redémaré on peut tester l'instalation dans le terminal avec la commande "dcdiag".
![Sans titre 17](https://github.com/user-attachments/assets/8e732759-59b9-42cd-8b01-ef5e2d5637b8)
