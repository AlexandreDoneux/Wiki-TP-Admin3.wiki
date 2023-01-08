# TP1 : Installation et découverte de l'hyperviseur ESXi

réalisé par : _Alexandre Doneux, 4 Octobre 2022_

## Table des matières

1. Introduction 
2. Installation ESXi, configuration de base 
3. Client web ESXi 
4. Réseau voulu 
5. Création des différentes VM 
6. Configuration vlans 
7. Conclusion
8. Bibliographie 

## 1. Introduction

Ce TP avait pour but de nous initier à l'hyperviseur ESXi, appartenant à la suite vsphere développé par VMware. Comprenons d'abord ce qu'est un hyperviseur.

> Un hyperviseur est un outil de virtualisation qui permet à plusieurs systèmes d'exploitation (OS) de fonctionner simultanément sur une même machine physique. [[1,2](https://github.com/AlexandreDoneux/Wiki-TP-Admin3/wiki/TP1-:-Installation-et-découverte-de-l'hyperviseur-ESXi#Bibliographie)]

Il existe deux types d'hyperviseurs : 
- type 1 (bare metal) : caractérisé par le fait qu'il est directement installé sur la couche hardware de la machine hôte. Il perds directement le contrôle du matériel.
- type 2 : comparable à un émulateur. Il est mis en place sur un système d'exploitation déjà présent.

ESXi est un hyperviseur de type 1. Mais pour ce premier TP de découverte nous allons le mettre en place sur l'OS de notre ordinateur. Nous l'utiliserons par la suite véritablement comme "bare metal".

![TP1vsTP](https://user-images.githubusercontent.com/94830560/194037176-c9ff5650-79ae-480c-97b2-8946a3f88526.png)

- Premier TP : comme expliqué nous allons mettre ESXi sur l'OS de notre ordinateur à l'aide d'un hyperviseur de type 2. On aura alors plusieurs VM dedans.
- Utilisation classique "bare metal" : ESXi est mis directement sur le hardware de la machine. C'est l'OS de la machine.
- Prochains TP : Nous allons sur un premier ESXi mettre un second ESXi ainsi qu'une VM supplémentaire. Le second ESXi sera utilisé pour créer toutes nos VM. La VM se trouvant sur le premier ESXi sera un FreeNAS utilisé pour stocker des données partagées du deuxième ESXi.

## 2. Installation d'ESXi
Nous allons ce TP installer ESXi sur notre OS et non directement en "bare metal" sur notre matériel. Il ne sera pas l'OS de base de notre machine. Nous créerons l'hyperviseur ESXi sur notre hyperviseur de type 2 (VM workstation ou fusion par exemple).

Commencez par télécharger le fichier .iso de la dernière version de VMware vSphere disponible. Il est disponible sur le [site officiel](https://customerconnect.vmware.com/fr/downloads/info/slug/datacenter_cloud_infrastructure/vmware_vsphere/7_0). Une version d'essai est disponible pendant 60 jours.

La mise en place ce fait de manière assez classique au début. Vous devez définir une taille disque pour ESXi, un type de clavier, le mot de passe pour l'utilisateur root, accepter les conditions d'utilisations, etc.

```
❗ Faites bien attention au clavier que vous choisissez pour éviter les erreurs de mot de passe. 
 Ce sera aussi le cas lors de la création des machines virtuelles sur l'ESX.
```

Après l'installation et le reboot vous devriez voir un écran ressemblant à : 

<img width="1025" alt="Capture d’écran 2022-10-05 à 00 39 20" src="https://user-images.githubusercontent.com/94830560/193943871-2c182701-6900-4ea5-a3cc-a585bca252f8.png">



En tapant l'adresse IP donnée dans un navigateur web vous aurez accès au client web permettant de piloter l'hyperviseur. Nous verrons cela au prochain point.

En pressant ``F12`` vous pouvez redémarrer ou éteindre l'hyperviseur. Avec ``F2`` vous avez accès à la configuration réseau de l'hyperviseur, aux logs, aux outils de troubleshooting et d'autres configurations diverses.

<img width="1021" alt="Capture d’écran 2022-10-05 à 00 40 03" src="https://user-images.githubusercontent.com/94830560/193943905-71383e98-695f-4b4a-9020-b8ccb7fbd700.png">


---
❗ *__Problème rencontré__* : la place que j'avais alloué pour l'hyperviseur ESXi (140 Go) avait été partitionné avec une partition VMFSL beaucoup trop grande. Le datastore (VMFS) créé de base faisait à peine 13 Go et je ne pouvait pas utiliser la place prise par la partition VMFSL pour en créer des nouveaux. J'étais dans une situation similaire à celle-ci : 

![pastedImage_0](https://user-images.githubusercontent.com/94830560/193942205-252719e5-e3f8-42c1-9d36-f2f623ae49fd.png)

[[7](https://github.com/AlexandreDoneux/Wiki-TP-Admin3/wiki/TP1-:-Installation-et-découverte-de-l'hyperviseur-ESXi#Bibliographie)]


*__Solution__* : Pour modifier la taille de la partition VMFSL créée au boot de ESXi on va interroger le boot initial et modifier le paramètre systemMediaSize en tapant ``systemMediaSize=min``. Cela forcera ESXi à créer la partition VMFSL avec une taille de 32 Go.
[[4,5,6](https://github.com/AlexandreDoneux/Wiki-TP-Admin3/wiki/TP1-:-Installation-et-découverte-de-l'hyperviseur-ESXi#Bibliographie)]

---

## 3. Le client web ESXi
Vous pouvez accéder au client ESXi depuis votre navigateur web en tapant l'IP affichée sur votre hyperviseur de type 2. C'est d'ailleurs la seule manière d'y accéder avec la version gratuite d'essai. Connectez-vous en utilisateur root avec le mot de passe que vous avez configuré plus tôt et vous accéderez au panel de contrôle.

<img width="1277" alt="Capture d’écran 2022-10-05 à 00 42 30" src="https://user-images.githubusercontent.com/94830560/193944042-1631fbdc-05fc-4c0e-ba79-76da7111ec39.png">

<img width="1274" alt="Capture d’écran 2022-10-05 à 00 43 07" src="https://user-images.githubusercontent.com/94830560/193944096-6d2d948b-38fd-4b19-902c-28d06e8e1a19.png">

Vous pouvez y voir l'ensemble des informations concernant votre hôte (hyperviseur ESXi) ainsi que des menus pour gérer les machines virtuelles, les datastores (stockages persistants de données) et les réseaux permettant la communication entre les différentes VM. On peut notamment voir la mémoire, le stockage et l'utilisation du CPU de l'hôte. On peut aussi y voir le type de CPU, les paramètres réseaux, etc.

## 4. Réseau voulu

Pour ce premier TP nous devons avoir deux VM se trouvant dans deux groupes de ports (VLAN) différents. L'une d'elle joue le rôle de serveur web tandis que l'autre joue le rôle de client et doit pouvoir accéder au site web hébergé sur la première. Une troisième VM servira de routeur pour pouvoir acheminer le traffic entre les groupes de ports et permettre un accès à internet.

![réseau TP1_1](https://user-images.githubusercontent.com/94830560/194044014-c4b1006e-e744-42d2-b1ce-78cab1397c21.png)

![réseau TP1_2](https://user-images.githubusercontent.com/94830560/194044036-f5b838da-4c55-42e3-9966-93cadce7c89f.png)

Au niveau de ESXi nous aurons donc trois machines virtuelles et un switch virtuel qui gère les communications entre-elles. Les VM client et web ont chacun une interface réseau dans leur groupe de ports respectif. La VM servant de routeur à une interface dans chaque VLAN (10 et 20) pour pouvoir communiquer avec les autres VM et gérer le trafique inter-VLAN. Elle possède également une interface réseau dans le VLAN 0 pour pouvoir accéder à internet.


## 5. Création des différentes VM

Nous allons créer les différentes VM mais n'allons pas tout de suite les mettre dans leur VLANs respectifs. Nous allons d'abord les mettre dans le VLAN 0 pour leur permettre d'avoir accès à internet et d'installer les différents packages nécessaires. Nous allons créer des VM CentOS 7.

Commencez par télécharger l'image .iso CentOS 7 disponible sur [le site officiel](https://www.centos.org/download/) et déplacez la dans le datastore1, créé de base par ESXi. Vu que les trois VM sont très similaires la meilleur manière de faire est de créer une VM, la préparer et ensuite la cloner. De cette manière seul les différences entre VM seront stockées et pas les VM en entier. Mais cette possibilité n'était pas disponible pour moi. 

### Créez une nouvelle machine virtuelle

Dans le menu "Machines virtuelles", vous allez cliquer sur "Créer/enregistrer une machine virtuelle". Choisissez "Créer une machine virtuelle" et continuez. Choisissez ensuite un nom, indiquez comme famille de système d'exploitation "Linux" et comme version "CentOS 7". Sur l'écran d'après sélectionnez le datastore dans lequel vous voulez stocker la VM. Sur l'avant dernier écran on peut modifier la mémoire, taille de la VM, adaptateurs réseaux, etc.

<img width="934" alt="Capture d’écran 2022-10-06 à 00 10 50" src="https://user-images.githubusercontent.com/94830560/194177827-7318e3e0-822d-4332-90a5-8d0aa2165108.png">


Choisissez les paramètres vous convenant et pour l'adaptateur réseau sélectionnez le groupe de ports créé par défaut (c'est le seul). Pour "lecteur CD/DVD" choisissez "fichier ISO banque de données" et sélectionnez l'image .iso centOS 7 téléchargée plus tôt. La dernière page fait un récapitulatif des différents paramètres de créations. Vous pouvez ensuite terminer la création. 

<img width="939" alt="Capture d’écran 2022-10-06 à 00 17 18" src="https://user-images.githubusercontent.com/94830560/194177836-4a77781d-1f2e-4161-9e28-821262b81436.png">

### Installation

Lancez la machine que vous venez de créer et éffectuez l mise en place classique d'un OS. Faites encore une fois bien attention au type de clavier sélectionné lorsque vous introduisez le mot de passe root. Cette étape peut prendre un peut de temps. une fois le rebooté terminé vous pourrez vous connecter avec le login root.


Vous pouvez modifier le type de clavier en console avec la commande : 
```
localectl set-keymap [clavier]
```
Vous pouvez voir l'ensemble des claviers disponibles avec : 
```
localectl list-keymaps
```
[[9](https://github.com/AlexandreDoneux/Wiki-TP-Admin3/wiki/TP1-:-Installation-et-découverte-de-l'hyperviseur-ESXi#Bibliographie)]

### Configuration adresses IP temporaires

En tapant la commande ``nmtui``vous aurez accès à la configuration réseau de la machine. Nous allons mettre une adresse IP temporaire pour permettre à la machine d'installer les divers paquets intéressant pour la suite (ex : bind-utils, net-tools, nano, ...). Sélectionnez "Edit a configuration", positionnez-vous sur la configuration souhaitez (la seule) et sélectionnez "Edit ...". Vous arriverez sur un panneau de configuration. 

<img width="799" alt="Capture d’écran 2022-10-06 à 00 23 57" src="https://user-images.githubusercontent.com/94830560/194177912-cdf59da1-fe3e-48e4-bae6-55e583596841.png">

<img width="802" alt="Capture d’écran 2022-10-06 à 00 25 49" src="https://user-images.githubusercontent.com/94830560/194177923-c42dd374-d271-455f-9d93-fb8851bbd428.png">


1. Pour "IPv4 configuration" sélectionnez "Manuel" et sélectionnez "Show"
2. Insérez une adresse IP (ex : 192.168.0.1, 192.168.0.2, ...)
3. Insérez comme passerelle par défaut la passerelle de la machine hôte (visible facilement sur le panneau de contrôle de l'hôte)
4. Insérez comme DNS ``1.1.1.1``
5. Sélectionnez "Automatically connect"

<img width="802" alt="Capture d’écran 2022-10-06 à 00 31 38" src="https://user-images.githubusercontent.com/94830560/194177938-8e05988a-bf0f-4360-aa77-265a2e90e6c4.png">


Vous pouvez ensuite quitter le mode de configuration réseau et raffraichir la configuration avec la commande ``systemctl restart network``. Vérifiez la connectivité avec ``ping 1.1.1.1``.

### Installation de paquets

Commencez par faire une mise à jour de tous les paquets présents : 
```
yum upgrade
```
> Différence entre ``yum upgrade``et ``yum update`` : update mets à jour les paquets. upgrade fait la même chose mais supprime également les paquets obsolètes.

Faites ensuite plusieurs hum Install de paquets intéressants permettant notamment d'utiliser les commandes ifconfig, dig, traceront, nano, etc. : 
```
yum install net-tools
yum install bind-utils
yum install traceroute
yum install nano
```

Pour la VM web vous devez également installer ``httpd``, et pour la VM client vous devez installer ``lynx`` en plus, un browser web.

### Lancement service web sur la VM web

Pour mettre en place le site web vous devrez sur la VM web taper la commande : 
```
systemctl start httpd
```
Vous pouvez vérifier le bon fonctionnement en essayant d'y atteindre avec le web browser lynx depuis la VM client.

## 6. Configurations des VLANs

Déplaçons les VM dans les différents groupes de ports. Commencez d'abord par créer les nouveaux groupes de ports dans le menu "Mise en réseau" dans l'onglet "groupes de ports". Donnez un nom, un ID de VLAN (numéro de VLAN) ainsi que le switch virtuel qui gèrera la communication de ce VLAN. Utilisez le switch créé par défaut, vSwitch0. On va créer les VLAN 10 et 20. Le premier utilisera la plage d'adresses 192.168.10.0/24 et le second 192.168.20.0/24.

Rendez vous ensuite dans les paramètres des VM client et web. Changez leur adaptateur réseau de VLAN, VLAN 10 pour la VM client et VLAN 20 pour la VM web. Dans le cas de la VM servant de routeur on va garder l'adaptateur réseau dans le VLAN 0 pour qu'il garde un accès à internet. On va aussi lui ajouter deux adaptateurs réseau. Un qu'on mettra dans le VLAN 10 et l'autre dans le VLAN 20. De cette manière la VM routeur aura accès à internet, au VLAN 10 et au VLAN 20. Il pourra gérer la communication inter-VLAN. 

<img width="187" alt="Capture d’écran 2022-10-07 à 00 33 00" src="https://user-images.githubusercontent.com/94830560/194430743-58834e73-702b-4591-a353-b21506a8f2d7.png">

On va ensuite modifier les adresses IP des connexions/interfaces des VM avec ``nmtui`` : 
- 192.168.10.2 pour la VM client
- 192.168.20.2 pour la VM web
- 192.168.10.1, 192.168.20.1 et 192.168.0.1 pour la VM routeur (chacune représente une interface sur un VLAN)

![réseau TP1_2](https://user-images.githubusercontent.com/94830560/194431886-45b62167-9e53-42b2-9d48-3e2c641e8a68.png)

Pour les gateway des VM client et web utilisez les IP des interfaces routeur dans le VLAN correspondant (192.168.10.1 et 192.168.20.1). Pour les gateway des interfaces de la VM routeur mettez l'adresse IP de la gateway de l'hôte. N'oubliez pas de mettre jour le réseau avec ``systemctl restart network``.


## 7. Conclusion

Malgré plusieurs heures passées à essayer de comprendre pourquoi, je n'ai aucune connexion entre VLAN et aucune connexion internet depuis la VM client et la VM web. J'ai pourtant bien une connexion de la VM routeur vers internet. Le problème semble être au niveau de la connexion entre une VM et l'interface de la VM routeur correspondant (Pas de connexion entre 192.168.20.2 et 192.168.20.1). Pourtant j'ai bien les routes dans la table de routage. 

<img width="633" alt="Capture d’écran 2022-10-07 à 01 06 59" src="https://user-images.githubusercontent.com/94830560/194434473-8b94b540-7b7f-4faa-982e-93ed13cf91c7.png">

# Bibliographie

| N°  | Auteur | Date de rédaction | Date de consultation | Titre | Lien | 
|---|---|---|---|---|---|
| 1 |Écrit et vérifié par la communauté|12 Février 2022| 4 Octobre 2022 | Wikipedia - Hyperviseur | https://fr.wikipedia.org/w/index.php?title=Hyperviseur&oldid=190771446 |
| 2 |Compufirst - Alix| - | 4 Octobre 2022 | Qu'est-ce qu'est un hyperviseur | https://www.compufirst.com/compufirst-lab/serveur/qu-est-ce-qu-un-hyperviseur/main.do?appTreeId=45692 |
| 3 |Mustbegeek - Bipin |24 Aout 2012| 4 Octobre 2022 | Difference between vSphere, ESXi and vCenter | https://www.mustbegeek.com/difference-between-vsphere-esxi-and-vcenter/ |
| 4 |William Lam|5 Février 2020| 4 Octobre 2022 | Changing the default size of the ESX-OSData volume in ESXi 7.0 | https://williamlam.com/2020/05/changing-the-default-size-of-the-esx-osdata-volume-in-esxi-7-0.html |
| 5 |Documentation VMware|4 Mai 2022| 4 Octobre 2022 | ESXi System Storage Overview | https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.esxi.upgrade.doc/GUID-474D003B-C6FB-465D-BC1B-5FD30F8E2209.html |
| 6 |Documentation VMware|16 Février 2021| 4 Octobre 2022 | Enter Boot Options to Start an Installation or Upgrade Script | https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.esxi.upgrade.doc/GUID-A33C4CAB-18EE-4C8C-A55D-8AD7E8042BFA.html |
| 7 |VMwareCommunities - Chris_Redz|29 Avril 2020| 4 Octobre 2022 | - | https://communities.vmware.com/t5/ESXi-Discussions/VMFSL-partition-taking-50-of-disk-space/m-p/2303596 |
| 8 |Documentation VMware|31 Mai 2022| 4 Octobre 2019 | Clone a Virtual Machine in the vSphere Clien | https://docs.vmware.com/en/VMware-vSphere/6.0/com.vmware.vsphere.hostclient.doc/GUID-5C504B67-CDB3-42FC-8B3B-737201A725DD.html|
| 9 |Linuxconfig.org|6 Juillet| 4 Octobre 2019 | How to change system keyboard keymap layout on CentOS 7 Linux | https://linuxconfig.org/how-to-change-system-keyboard-keymap-layout-on-centos-7-linux|
