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

