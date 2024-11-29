TP réalisé par Jerome, Florian et Tony.  
# Création deuxième Proxmox.  

![image png](https://github.com/user-attachments/assets/8e0df528-7a13-4ecb-8b36-e7a5489dc22b)

Pour le paramétrage réseau du deuxième Proxmox configuré comme ci-dessous.

Hostname (FQDN) : hyp-stu-122.ephec.lab (erreur sur le screen)

IP Address : 172.16.0.212

La Gateway : 172.16.0.1

DNS Server : Celui que vous voulez (ici 1.1.1.1)

![image](https://github.com/user-attachments/assets/6b98b5b8-b499-4ec1-9ffe-18f65c1f2577)

Valider et installer complètement Proxmox.

![image-2](https://github.com/user-attachments/assets/610107cf-cb8b-48a7-8e6e-0d0a74a0972a)

![image-3](https://github.com/user-attachments/assets/efabe6fd-debf-4af2-a56f-49753ccdf37b)

# Créez trois nouveaux Linux bridges. 


![image-4](https://github.com/user-attachments/assets/f10e1d03-b4db-4f56-9ef3-b4feeeff6ac9)

Un bridge que vous appelez 'san'.

Donnez-lui l’IP 10.250.1.212 et l'IP 10.250.1.212 sur le deuxième Proxmox.

Mettez le MTU à 9000.

![image-5](https://github.com/user-attachments/assets/987d414c-e276-428f-b427-36ef18be3239)


Un autre bridge que vous appelez 'migration'.

Donnez-lui l’IP 10.250.12.12.

![image-8](https://github.com/user-attachments/assets/20c8005e-1422-4a43-a1a8-41eb67bc901f)

Et sur le deuxième Proxmox avec l'IP 10.250.12.212.

![image-7](https://github.com/user-attachments/assets/99597fd4-03ba-4783-8655-4a0af68b3f6d)

Un dernier bridge que vous appelez 'lan'.

Ne lui donnez pas d’IP.

Activez les VLAN dessus.

![image-9](https://github.com/user-attachments/assets/69f22686-e63e-421c-8abd-21d9d0fd27c8)





# Création des cluster.  
Ici nous allons créer un cluster sur le premier hyperviseur pour pouvoir gérer plusieurs serveurs.   
Cluster name : cluster-12  
Cluster Network : migration  
![image-10](https://github.com/user-attachments/assets/a360a183-4c5f-4850-9b27-049a3848220e)  
Ici cliquez sur join information puis sur copy pour pouvoir avoir les paramètres du cluster.  
![image-11](https://github.com/user-attachments/assets/46a0077b-d6a3-439f-90c0-8feec2c6b5b6)
Ensuite allez sur le deuxième hyperviseur et cliquez sur join cluster, coller ce que vous venez de copier dans 'information', mettez le password que vous utilisez pour vous connectez au premier hyperviseur, et dans cluster network mettez le bridge migration. Enfin cliquez sur Join Cluster.   
![image-12](https://github.com/user-attachments/assets/72e2dc55-b5aa-4c72-be1b-7c2d8e35190c)

Malheureusement on ne pouvait pas continuer la suite car on n'arrive plus à se connecter au 2ème hyperviseur même si les 2 hyperviseur peuvent communiquer car les pings entre eux fonctionnent.

![image](https://github.com/user-attachments/assets/2e5bcbf9-7010-4e5d-92c9-dcffb2039206)
![image](https://github.com/user-attachments/assets/24cf1e8a-cdeb-4043-94f9-10b83c51bc92)

alors que on peut voir que notre cluster a bien été créé : 
![image](https://github.com/user-attachments/assets/bb65337f-1a43-4595-9af3-2cadbb65c546)

Dans notre centre de données dans les option mettez bien le réseau migration créer dans les paramètre de migration pour qu'il utilise se réseau pour migrer les VMs.
![1](https://github.com/user-attachments/assets/e27bf6ab-9105-4fec-942c-9de9d307eb50)

# Configuration du SAN

Créer un nouveau stockage (iSCSI) dans le centre de données.

![Sans titre 2](https://github.com/user-attachments/assets/7cd5873b-ca1c-4b45-8719-dff114bee0a7)

Mettez les configuration suivantes

Pour la cible choisissez celle correspondant au numéro de votre groupe(GID) ici le groupe 12. 

![Sans titre 3](https://github.com/user-attachments/assets/f4741672-c685-4f6e-90de-907f5947d85f)


Créer un LVM aussi dans le centre de données.
![Sans titre 4](https://github.com/user-attachments/assets/c86425db-48e8-4f53-a674-3c0c739d9da2)

Mettez les configuration suivantes

Pour le volume de base prenez bien celui de votre groupe(pour ici encore 12).

![Sans titre 5](https://github.com/user-attachments/assets/f2341b4f-fddc-4bd2-a94e-2bf28bceba46)

