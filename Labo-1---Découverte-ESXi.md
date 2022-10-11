# Labo 1 - Découverte ESXi

## Les outils utilisés

* VmWare (Permet de créer et gérer plusieurs machines virtuelles)
* [ESXi](https://customerconnect.vmware.com/fr/downloads/info/slug/datacenter_cloud_infrastructure/vmware_vsphere/7_0) (Hyperviseur de type 1 créé par VMware qui permet de déployer des ordinateurs virtuels)
* [CentOS](https://www.centos.org/download/) (Distribution Linux)

## 1. Création de la machine virtuelle ESXi sur VMWare

La première étape est la création de la machine virtuelle ESXi sur VMWare.

Prérequis : un hyperviseur de type 2 (VMware ou VirtualBox)

Nous allons donc créer une nouvelle machine virtuelle sur VMWare grâce au menu `File`.

![1](https://user-images.githubusercontent.com/64077468/194956058-aa3e5490-5139-401f-b426-8bd4f6aab0a3.JPG)

Ensuite, cliquer sur `next` jusqu'au choix de l'ISO utilisé et sélectionner l'`ISO ESXi`.

![2](https://user-images.githubusercontent.com/64077468/194956549-ab028e50-4c8f-4de3-94df-3ea9796bb5e5.JPG)

Cliquer sur `next` jusqu'au choix de l'espace de stockage et remplacer 142Gb par `20Gb` (ESXi n'a pas besoin de plus d'espace de stockage).

![3](https://user-images.githubusercontent.com/64077468/194957227-accfcb6f-0456-44ef-847a-5621acc4362a.JPG)

Terminer la création de la machine virtuelle en cliquant sur `next` puis `finish`.


### Installation et configuration d'ESXi

Commencer par `lancer` la machine virtuelle ESXi et attendre qu'elle termine de se lancer.

![4](https://user-images.githubusercontent.com/64077468/194958416-38720d55-bbf4-4e86-b07d-2702ea82177e.JPG)

Une fois le premier message d'installation affiché, appuyer sur `enter` pour continuer (n'oublier pas de bien cliquer sur l'écran de la VM pour que le curseur soit utilisable dans la VM).

![5](https://user-images.githubusercontent.com/64077468/194958756-bf7c7e8f-e5d1-4ddf-ab7b-1b971c955d96.JPG)

Accepter les conditions d'utilisations d'ESXi en appuyant sur `F11` et vérifier que le stockage est correctement sélectionné puis appuyer sur `entrer` pour continuer.

![6](https://user-images.githubusercontent.com/64077468/194959719-44233de8-de69-482b-a49d-7cde9316fa59.JPG)

Sélectionné la langue souhaitée pour le clavier de la machine ESXi en utilisant les flèches du clavier puis appuyer sur `enter`.

Choisir un mot de passe pour le compte root et le confirmer puis appuyer sur `entrer` pour continuer la configuration. Attention le mot de passe doit contenir au moins 7 caractères dont un spécial.

![7](https://user-images.githubusercontent.com/64077468/194960974-f9740a97-aaab-48e9-9656-243cdd2ba2c4.JPG)

Terminer l'installation d'ESXi en appuyant sur `F11` et attendre la fin de l'installation. 

Une fois l'installation terminée, appuyer sur `entrer` pour redémarrer la machine virtuelle qui se relancera seule par la suite.


### Connexion à ESXi

Lorsque la machine virtuelle est redémarrée, vous aurez une page similaire à celle-ci.

![8](https://user-images.githubusercontent.com/64077468/194962265-d308e782-70c3-40d9-8529-4b86973a8cdd.JPG)

L'information utile pour la connexion à l'interface de gestion d'ESXi est dans la zone jaune, il suffit d'ouvrir un navigateur et d'y taper l'adresse IP.

Vous arrivez sur la page de connexion et vous devrez simplement vous connecter avec `root` et `votre mot de passe`

![9](https://user-images.githubusercontent.com/64077468/194963433-e2cb828a-8cde-402c-b04d-a4d35efd9256.JPG)

## 2. Création de deux machine virtuelles Centos7 sur ESXI

Prérequis : Une machine virtuelle ESXi 

### Installation et configuration du serveur Web Centos

Une fois connecté à distance sur votre machine virtuelle ESXI, dans l'onglet `Hôte` qui se trouve à gauche.
Aller sur `Créer/Enregistrer une VM `

![homepag](https://user-images.githubusercontent.com/64150556/195065750-291e9d8f-ad1d-4f53-ba12-670b918e1509.png)

Vous entrez donc dans le menu de création d'un VM, choisissez alors `créer une machine virtuelle`

![crea1](https://user-images.githubusercontent.com/64150556/195066207-69da0ee1-486f-4eff-8ac8-1262e63318a4.png)

Ensuite il faut donner un nom à votre VM (de préférence un nom en rapport avec sa fonctionnalité, ici `server_web`. 
Spécifier la compatibilité, dans notre cas c'est la Machine virtuelle ESXi7.0. 
Choisir  la famille du système d'exploitation invités, ici Linux et choisir aussi la version, Centos 7.
Appuyer ensuite sur `suivant`.

![crea2](https://user-images.githubusercontent.com/64150556/195067067-c2ba5fef-ca31-4c1d-95ae-dccad7e0bfe8.png)

L'étape suivante et la sélection du stockage. Pour cela il faut choisir le data store que vous souhaitez. (nous verrons la création de datastore un peu plus loin dans le rapport)

![crea3](https://user-images.githubusercontent.com/64150556/195068390-e5e169fe-74af-401f-bda8-68886741ed85.png)

La dernière étape consiste à configurer la VM, choisir les différents paramètres. Attention vous pouvez avoir une erreur durant cette étape, il faut que la capacité du disque dure soit en dessous de la capacité max du datastore.(4Go sont largement suffisance dans notre cas). Cliquer ensuite sur `suivant`. 

![crea4](https://user-images.githubusercontent.com/64150556/195070351-fd382013-6038-481b-8547-1ecc01f4ec67.png)

Et enfin l'installeur proposer un récapitulatif de la configuration et des paramètres de la VM. 

Il suffit dont de suivre le même procédé pour la seconde machine virtuelle. 

## 3. Configuration du serveur web
## 4. Configuration de la machine "client"
## 5. Configurer le vswitch de votre hyperviseur afin d’avoir deux ports groups (VLANs)
## 6. Créer et configurer une machine virtuelle qui servira de routeur entre ces deux ports groups
## 7. Déplacer le client dans un des port group
## 8. Déplacer le serveur web dans l’autre port group






 

