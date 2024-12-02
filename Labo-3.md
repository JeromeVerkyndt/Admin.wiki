TP réalisé par Jerome, Florian et Tony.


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

Pour le réseau, choisissez le réseau "LAN".

![10](https://github.com/user-attachments/assets/828193bc-fba8-4c2e-8862-4ccf983badc1)

Confirmer la création de la VM.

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

# Configuration du serveur DHCP

Toujours dans le Server Manager, on vas dans Tools, sélectionnez DHCP. Cela ouvre l'interface de gestion du serveur DHCP.
![image](https://github.com/user-attachments/assets/e1b7072a-0879-4265-b1f7-03d88d012bc4)

Créer une plage :
* Sur le serveur DHCP, puis sur IPv4.
* Clic droit et sélectionnez New Scope.

![image](https://github.com/user-attachments/assets/66db5d4f-cd09-4fc8-b56b-c2aaa81072c7)
![image](https://github.com/user-attachments/assets/dadc9b49-600b-40e8-b4ab-5655983468d9)

Configurer la plage d'IP : 

![image](https://github.com/user-attachments/assets/6f90ad0c-6672-4ec7-bf33-f5a2cb557bb0)
![image](https://github.com/user-attachments/assets/d7922691-aeff-4ad1-9a59-0895b2f70bac)

Configurer la durée (lease duration): 

![image](https://github.com/user-attachments/assets/f881bfa8-0e19-42b9-b923-f0dbdf3e759c)

Configurer manuellement le default gateway : 

![image](https://github.com/user-attachments/assets/6153b00a-88d1-4d60-b6b6-467f6c25c965)
![image](https://github.com/user-attachments/assets/9a335800-a5ca-430d-a8b8-3cd3c2a22421)

# Configuration du serveur DNS

Dans cette section, nous commencerons par configurer une zone de recherche inversée sur le serveur DNS associé à l'Active Directory. Ensuite, nous apprendrons à créer des enregistrements PTR pour permettre la résolution inverse des adresses IP.

Accéder à l'interface DNS :
Dans le Server Manager, allez dans Tools > DNS.
Vous verrez vos zones de recherche directes existantes, tandis que la section des zones de recherche inversée sera vide.

![image](https://github.com/user-attachments/assets/64390e19-bc72-4ec9-b68c-ae91d836d655)

L'étape intitulée Nom de la zone de recherche inversée est cruciale, car elle contient le champ ID réseau, où il faut spécifier le sous-réseau correspondant à la zone de recherche inversée.
Dans cet exemple, "10.12.1.1" est indiqué, car cette zone est liée au réseau "10.12.1.0/24". La zone sera alors nommée : 1.12.10.in-addr.arpa.
![image](https://github.com/user-attachments/assets/aad64c88-e749-4764-8835-23087e58831e)
![image](https://github.com/user-attachments/assets/b4356b5d-9349-4495-9390-b75aaad9ff31)

# Configuration de l'Active Directory

Dans Server Manager, allez dans Tools > Active Directory Users and Computers pour accéder à l'interface de gestion de l'Active Directory.

![image](https://github.com/user-attachments/assets/a18e9e87-ec75-4953-b202-14da3392d552)
![image](https://github.com/user-attachments/assets/d7b6bd43-8fb0-4af0-8c38-eb43699b010d)

Création des OU : utilisateurs, groupes et ordinateurs

![image](https://github.com/user-attachments/assets/d2e61638-343d-4eff-85be-b5eb48b9e69e)
![image](https://github.com/user-attachments/assets/99e448f2-9f95-4788-8c41-b94a79ae58e9)

Création des groupes : 
* Dans l'OU groupes -> clic droit -> nouveau groupe
* et on le nomme student

![image](https://github.com/user-attachments/assets/e5bf91c8-8214-4e7a-a758-93b364235fe6)
![image](https://github.com/user-attachments/assets/403dfdf9-b13f-445b-918d-42c16e3f9288)

Création des users : 
* Dans l'OU utilisateurs -> clic droit -> nouveau user
* Création du mdp

![image](https://github.com/user-attachments/assets/f9e5c3a8-f9b0-4d6d-933e-6c2409074d5c)
![image](https://github.com/user-attachments/assets/e22c27ae-5d76-4926-8e46-de03a106f246)
![image](https://github.com/user-attachments/assets/e5f1278f-9565-4f57-902f-afb1a585d80f)

Ajout des users fraichement créé dans leur groupe assigné : 

![image](https://github.com/user-attachments/assets/07f203ec-40d4-4b07-b160-5ea35673da0d)
![image](https://github.com/user-attachments/assets/e7d287ee-4ef9-47be-be25-aef40d6959a9)

Cliquez sur Add, puis sur Advanced pour rechercher les utilisateurs.

Cliquez sur Find Now, sélectionnez les utilisateurs souhaités, puis ajoutez-les au groupe.

![image](https://github.com/user-attachments/assets/0824fecc-da7d-4fa2-a465-c5b539982621)  

# Ajout machine client dans le réseau  
Ici on va cliquer sur l'ip en bleu qu'on a mis pour avoir internet, on clique sur 'network' puis sur 'Properties' puis encore sur 'Properties' quand on est dans internet Protocol Version 4 (ICP/IPv4).  
Ensuite dans 'Prefered DNS server' on met l'ip de notre machine server qui est 10.12.1.1 puis on clique sur 'OK'.  
![image](https://github.com/user-attachments/assets/7f4eaa8d-f047-4cc4-ade7-05b66178cc01)  
Ici on clique sur le texte bleu du nom de la machine et on clique sur 'change' pour changer le member of vu qu'on veut qu'il soit dans le Domain qu'on a créer. On met le domain qui est 'stu12.lab' et on clique sur 'OK'.   
![image](https://github.com/user-attachments/assets/5f2881be-7bb6-42bb-b185-d31e038e611d)  
Ensuite on devrait accéder à une page de connexion utilisateur et on se connecte avec l'utilisateur qu'on a créer sur la machine server.  
![image](https://github.com/user-attachments/assets/5381dbc5-9ecc-4837-b806-13ec16063687)  
![image](https://github.com/user-attachments/assets/7288d4d2-916d-4a11-8ad1-b6cfa0f79325)  
restart  
![image](https://github.com/user-attachments/assets/b3513df1-d9f7-4926-9870-5891cbd806c3)  
![image](https://github.com/user-attachments/assets/8d3f3eb2-76e4-4c36-ad18-1d5fe3165776)  
cliquer sur new  
![image](https://github.com/user-attachments/assets/e060f826-4260-4b16-b542-46be480b009f)  

![image](https://github.com/user-attachments/assets/e1b043e6-beb1-4ffb-8087-1cba744f0dfb)  
![image](https://github.com/user-attachments/assets/da9409ba-eafa-4817-a15a-f0944dba40e0)  
![image](https://github.com/user-attachments/assets/5778a36f-771a-4ed5-961d-95c087a28190)  
![image](https://github.com/user-attachments/assets/fa2c4530-814d-4d2a-9199-6710b29a0469)  
![image](https://github.com/user-attachments/assets/8c7d6ad3-cd55-4ac9-947c-990bbaab87d7)  
![image](https://github.com/user-attachments/assets/4e4b3760-7d83-4efe-ad03-711dff7ca68c)  




  












