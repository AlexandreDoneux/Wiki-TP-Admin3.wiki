# TP1 : Installation et découverte de l'hyperviseur ESXi

réalisé par : _Alexandre Doneux, 4 Octobre 2022_

## Table des matières

1. Introduction (hyperviseur ? c'est quoi?)
2. Installation ESXi, configuration de base (explication problème partitions)
3. Client web ESXi (différentes parties)
4. Réseau voulu (ce que demande le TP)
5. Création des différentes VM (téléchargement .osi, tous dans vlan 0, IP de base? , téléchargement des paquets, ...)
6. Configuration vlans (vswitch, IP correctes (nouvelles gateways, IP, VM routeur, ...)
7. Conclusion, ce qui ne fonctionne pas (+ preuves)
8. Bibliographie 

## 1. Introduction

Ce TP avait pour but de nous initier à l'hyperviseur ESXi, appartenant à la suite vsphere développé par VMware. Comprenons d'abord ce qu'est un hyperviseur.

> Un hyperviseur est un outil de virtualisation qui permet à plusieurs systèmes d'exploitation (OS) de fonctionner simultanément sur une même machine physique. [****]

Il existe deux types d'hyperviseurs : 
- type 1 (bare metal) : caractérisé par le fait qu'il est directement installé sur la couche hardware de la machine hôte. Il perds directement le contrôle du matériel.
- type 2 : comparable à un émulateur. Il est mis en place sur un système d'exploitation déjà présent.

ESXi est un hyperviseur de type 1. Mais pour ce premier TP de découverte nous allons le mettre en place sur l'OS de notre ordinateur. Nous l'utiliserons par la suite véritablement comme "bare metal".

[DESSIN DE DIFFÉRENCES]


## 2. Installation d'ESXi
Nous allons ce TP installer ESXi sur notre OS et non directement en "bare metal" sur notre matériel. Il ne sera pas l'OS de base de notre machine. Nous créerons l'hyperviseur ESXi sur notre hyperviseur de type 2 (VM workstation ou fusion par exemple).

Commencez par télécharger le fichier .iso de la dernière version de VMware vSphere disponible. Il est disponible sur le [site officiel](https://customerconnect.vmware.com/fr/downloads/info/slug/datacenter_cloud_infrastructure/vmware_vsphere/7_0). Une version d'essai est disponible pendant 60 jours.

La mise en place ce fait de manière assez classique au début. Vous devez définir une taille disque pour ESXi, un type de clavier, le mot de passe pour l'utilisateur root, accepter les conditions d'utilisations, etc.

```
❗ Faites bien attention au clavier que vous choisissez pour éviter les erreurs de mot de passe. 
 Ce sera aussi le cas lors de la création des machines virtuelles sur l'ESX.
```

Après l'installation et le rebooté vous devriez voir un écran ressemblant à : 

<img width="1025" alt="Capture d’écran 2022-10-05 à 00 39 20" src="https://user-images.githubusercontent.com/94830560/193943871-2c182701-6900-4ea5-a3cc-a585bca252f8.png">



En tapant l'adresse IP donnée dans un navigateur web vous aurez accès au client web permettant de piloter l'hyperviseur. Nous verrons cela au prochain point.

En pressant ``F12`` vous pouvez redémarrer ou éteindre l'hyperviseur. Avec ``F2`` vous avez accès à la configuration réseau de l'hyperviseur, aux logs, aux outils de troubleshooting et d'autres configurations diverses.

<img width="1021" alt="Capture d’écran 2022-10-05 à 00 40 03" src="https://user-images.githubusercontent.com/94830560/193943905-71383e98-695f-4b4a-9020-b8ccb7fbd700.png">


---
❗ *__Problème rencontré__* : la place que j'avais alloué pour l'hyperviseur ESXi (140 Go) avait été partitionné avec une partition VMFSL beaucoup trop grande. Le datastore (VMFS) créé de base faisait à peine 13 Go et je ne pouvait pas utiliser la place prise par la partition VMFSL pour en créer des nouveaux. J'étais dans une situation similaire à celle-ci : 

![pastedImage_0](https://user-images.githubusercontent.com/94830560/193942205-252719e5-e3f8-42c1-9d36-f2f623ae49fd.png)

[*****]


*__Solution__* : Pour modifier la taille de la partition VMFSL créée au boot de ESXi on va interroger le boot initial et modifier le paramètre systemMediaSize en tapant ``systemMediaSize=min``. Cela forcera ESXi à créer la partition VMFSL avec une taille de 32 Go.

---

## 3. Le client web ESXi
Vous pouvez accéder au client ESXi depuis votre navigateur web en tapant l'IP affichée sur votre hyperviseur de type 2. C'est d'ailleurs la seule manière d'y accéder avec la version gratuite d'essai. Connectez-vous en utilisateur root avec le mot de passe que vous avez configuré plus tôt et vous accéderez au panel de contrôle.

<img width="1277" alt="Capture d’écran 2022-10-05 à 00 42 30" src="https://user-images.githubusercontent.com/94830560/193944042-1631fbdc-05fc-4c0e-ba79-76da7111ec39.png">

<img width="1274" alt="Capture d’écran 2022-10-05 à 00 43 07" src="https://user-images.githubusercontent.com/94830560/193944096-6d2d948b-38fd-4b19-902c-28d06e8e1a19.png">

Vous pouvez y voir l'ensemble des informations concernant votre hôte (hyperviseur ESXi) ainsi que des menus pour gérer les machines virtuelles, les datastores (stockages persistants de données) et les réseaux permettant la communication entre les différentes VM.

## 4. Réseau voulu

## 5. Création des différentes VM

## 6. Configurations des VLANs

## 7. Conclusion

# Bibliographie

