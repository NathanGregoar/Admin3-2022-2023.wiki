# Labo 1 - Découverte ESXi

## Les outils utilisés

* VmWare (Permet de créer et gérer plusieurs machines virtuelles)
* [ESXi](https://customerconnect.vmware.com/fr/downloads/info/slug/datacenter_cloud_infrastructure/vmware_vsphere/7_0) (Hyperviseur de type 1 créé par VMware qui permet de déployer des ordinateurs virtuels)
* [CentOS](https://www.centos.org/download/) (Distribution Linux)

## Création de la machine virtuelle ESXi sur VMWare

La première étape est l'installation d'ESXi sur VMWare.

Nous allons donc créer une nouvelle machine virtuelle sur VMWare grâce au menu `File`.

![1](https://user-images.githubusercontent.com/64077468/194956058-aa3e5490-5139-401f-b426-8bd4f6aab0a3.JPG)

Ensuite, cliquer sur `next` jusqu'au choix de l'ISO utilisé et sélectionner l'`ISO ESXi`.

![2](https://user-images.githubusercontent.com/64077468/194956549-ab028e50-4c8f-4de3-94df-3ea9796bb5e5.JPG)

Cliquer sur `next` jusqu'au choix de l'espace de stockage et remplacer 142Gb par `20Gb` (ESXi n'a pas besoin de plus d'espace de stockage).

![3](https://user-images.githubusercontent.com/64077468/194957227-accfcb6f-0456-44ef-847a-5621acc4362a.JPG)

Terminer la création de la machine virtuelle en cliquant sur `next` puis `finish`.


## Installation et configuration d'ESXi

