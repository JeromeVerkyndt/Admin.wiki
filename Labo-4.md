TP réalisé par Jerome, Florian et Tony.

# Laboratoire
## Prérequis
### Lecture
Avant de commencer, je vous conseille de lire les articles suivants pour bien comprendre ce
qu’est un active directory et comment le FSMO rentre en jeu dans ce cadre :
* What is a domain controller de Malwarebyte
* 5 FSMO Roles in Active Directory de Varonis
* Active Directory FSMO roles in Windows de Microsoft
### Deuxième Domaine Controller
Dans le cadre de ce laboratoire, vous aller devoir basculer des rôles depuis un active
directory vers l’autre. Il vous est donc nécessaire de déployer un deuxième active directory
dans votre infrastructure. Vous pouvez réutiliser votre poste client à cet effet.      

Vous devrez également avoir deux domaines différents dans votre fort pour certaines
manipulations

## Résumé des articles
### Les rôles FSMO : 
Active Directory repose sur cinq rôles FSMO, chacun ayant une fonction unique pour éviter les conflits :

1. **Schema Master** : Responsable des modifications du schéma, comme l’ajout de nouveaux attributs.
2. **Domain Naming Master** : Assure l’unicité des noms de domaine dans la forêt.
3. **RID Master** : Attribue des identificateurs pour la création d’objets (utilisateurs, groupes).
4. **PDC Emulator** : Gère la synchronisation horaire, les changements de mot de passe, et les verrouillages de comptes.
5. **Infrastructure Master** : Met à jour les références entre domaines.   
        
**Pourquoi sont-ils importants ?**      
Ces rôles garantissent la cohérence des données et la gestion fluide des opérations réseau. Leur perte peut entraîner des dysfonctionnements comme l’impossibilité de créer des objets ou de gérer les authentifications. Dans des situations critiques, il est possible de transférer ou de récupérer ces rôles pour rétablir les services.

## FSMO: Schema Master
### Scénario
Le contrôleur de domaine détenant le rôle de Schema Master est éteint.

### Actions
* Éteignez le contrôleur de domaine détenant le rôle de Schema Master.
* Tentez d'ajouter un nouvel attribut au schéma Active Directory en utilisant ADSI Edit.
### Questions
1. Que constatez-vous ?          
     * Les modifications du schéma Active Directory échouent.
2. Pourquoi les modifications au schéma ne peuvent-elles pas être effectuées ?             
     * Le rôle de Schema Master est responsable des mises à jour du schéma Active Directory. Lorsqu’il est indisponible, aucun autre contrôleur de domaine ne peut exécuter cette tâche, car le rôle n’est pas transféré automatiquement.
3. Étapes et résultats observés :           
     * Tentative d'ajout d'un attribut via ADSI Edit → Erreur indiquant l'indisponibilité du rôle de Schema Master.

## FSMO: Domain Naming Master
### Scénario
Le contrôleur de domaine détenant le rôle de Domain Naming Master est éteint.

### Actions
* Éteignez le contrôleur de domaine détenant le rôle de Domain Naming Master.
* Essayez d'ajouter un nouveau domaine à la forêt en utilisant l'outil "Active Directory Domains and Trusts".
### Questions
1. Que constatez-vous ?
     * L’ajout du nouveau domaine échoue.
2. Pourquoi la création du nouveau domaine échoue-t-elle ?
     * Le rôle de Domain Naming Master garantit l'unicité des noms de domaine dans la forêt. Sans lui, il est impossible de valider et de créer un nouveau domaine.
3. Étapes et résultats observés :
     * Tentative d’ajout d’un domaine → Message d’erreur ou échec de validation du domaine.

## FSMO: RID Master
### Scénario
Le contrôleur de domaine détenant le rôle de RID Master est éteint.

### Actions
* Éteignez le contrôleur de domaine détenant le rôle de RID Master.
* Tentez de créer dix nouveaux utilisateurs via l'outil "Active Directory Users and Computers".
### Questions
1. Que constatez-vous ?
     * La création de nouveaux utilisateurs peut échouer après un certain nombre.
2. Pourquoi la création des nouveaux utilisateurs peut-elle échouer ?
     * Le RID Master gère l’attribution de RIDs pour les objets créés dans le domaine. Une fois les RIDs disponibles localement épuisés, aucun nouvel objet ne peut être créé.
3. Étapes et résultats observés :
     * Création des premiers utilisateurs réussie, puis échec des créations supplémentaires.

## FSMO: PDC Emulator
### Scénario
Le contrôleur de domaine détenant le rôle de PDC Emulator est éteint.

### Actions
* Éteignez le contrôleur de domaine détenant le rôle de PDC Emulator.
* Essayez de changer le mot de passe d'un utilisateur et vérifiez la propagation du changement.
### Questions
1. Que constatez-vous ?
      * Les modifications de mot de passe échouent ou prennent beaucoup de temps à se propager.
2. Pourquoi les changements de mot de passe peuvent-ils échouer ?
      * Le PDC Emulator est la référence pour les modifications de mot de passe et leur propagation rapide dans le domaine.
3. Étapes et résultats observés :
      * Tentative de modification → Erreur ou délai important avant la prise en compte des modifications.

## FSMO: Infrastructure Master
### Scénario
Le contrôleur de domaine détenant le rôle d’Infrastructure Master est éteint.

### Actions
* Éteignez le contrôleur de domaine détenant le rôle d’Infrastructure Master.
* Déplacez un objet (par exemple, un utilisateur) entre deux domaines différents de la forêt.
* Vérifiez les références aux objets déplacés en utilisant ADSI Edit.
### Questions
1. Que constatez-vous ?
      * Les références inter-domaines aux objets déplacés ne sont pas mises à jour correctement.
2. Pourquoi les références aux objets déplacés peuvent-elles ne pas être correctement mises à jour ?
      * L’Infrastructure Master est chargé de maintenir la cohérence des GUID, SID et DN entre domaines. Son indisponibilité empêche la mise à jour des informations de référence.
3. Étapes et résultats observés :
      * Déplacement effectué → Références incorrectes ou SID non résolus.

## Failover
### Scénario 
* Choisissez deux rôles FSMO et basculez-les sur votre deuxième Domain Controller. 

### Actions
* Choix des rôles à basculer : RID Master et PDC Emulator.
* Étapes nécessaires :
1. Connection au deuxième contrôleur de domaine.
2. Ouvrez l’outil Active Directory Users and Computers ou utilisez PowerShell.
### Questions
1. Quels sont les impacts de la panne de chaque rôle FSMO ?

* Schema Master : Impossible de modifier le schéma AD.
* Domain Naming Master : Ajout de domaines à la forêt impossible.
* RID Master : Échec de la création de nouveaux objets après épuisement des RIDs locaux.
* PDC Emulator : Problèmes d’authentification et de synchronisation horaire.
* Infrastructure Master : Références inter-domaines non mises à jour.
2. Quelles stratégies pour minimiser ces impacts ?

* Mettre en place des contrôleurs de domaine redondants.
* Configurer une surveillance proactive des rôles FSMO.
* Documenter et tester régulièrement les procédures de transfert de rôle.
* Éviter de placer l’Infrastructure Master sur un serveur Global Catalog dans des environnements multi-domaines.

### Conclusion : 
Les rôles FSMO sont critiques pour garantir la cohérence des opérations dans Active Directory. Leur indisponibilité peut entraîner des problèmes tels que :           
impossibilité de créer des objets (RID Master), d’ajouter des domaines (Domain Naming Master), ou des échecs d’authentification (PDC Emulator).