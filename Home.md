## Consignes
Dans ce premier travail de troubleshooting, nous vous proposons de résoudre deux situations de troubleshooting liée à un dysfonctionnement du DHCP.  

Ce premier exercice est formatif : son objectif premier est de vous familiariser avec ce type de démarche. Les exercices ultérieurs compteront par contre pour l'évaluation du cours. Néanmoins, un petit bonus pourra être accordé aux étudiants qui auront soumis un rapport de qualité suffisante à cet exercice de troubleshooting DHCP.


**Echéances et modalités** 
Les échéances sont les suivantes : 

* Publication de l'exercice le jeudi 6 novembre
* Remise du rapport ici-même au plus tard mercredi 12 novembre à midi
* Correction collective lors du cours théorique du jeudi 13 novembre.  

En ce qui concerne les modalités de remise : 

* Deux exercices sont proposés, il est recommandé à chacun d'essayer de les résoudre pour s'exercer
* Un seul rapport par étudiant est demandé, choisissez donc l'exercice qui vous inspire le plus pour en faire le compte-rendu.

Le rapport doit suivre ce [template de rapport](https://moodle.ephec.be/mod/url/view.php?id=740780), et être publié sur un wiki Github dont vous donnerez l'URL ici.  

**Enoncé des exercices**

Voici ci-dessous un rapide descriptif des situations à débugger.  

Avant de les résoudre, prenez bien connaissance du [template de rapport](https://moodle.ephec.be/mod/url/view.php?id=740780), pour comprendre comment travailler.   Le point essentiel est de vous forcer à ne pas regarder les fichiers de configuration (ceux du serveur DHCP dans ce cas) avant d'avoir déduit par vous même, sur base de vos observations, quelle est l'erreur probable.  A ce moment là seulement, vous pourrez aller vérifier si votre hypothèse est correcte.  

Consignes de démarrage
Pour réaliser chaque exercice : 

1. télécharger le fichier .gns3project correspondant à l'exercice
2. transférez-le dans votre VM (un drag and drop devrait faire l'affaire, sinon voyez pour configurer un partage de dossier entre l'hôte et la VM)
3. double-cliquez sur le fichier : GNS3 devrait se lancer.  Démarrer toutes les machines du labo. 
4. démarrez le serveur dhcp en tapant la commande "dhcpd -d" dans le répertoire /etc/dhcp/. Grâce à l'option "-d", vous pourrez visualiser directement les logs sur la console.   
5. démarrez le résolveur en tapant la commande "bind -g" dans le répertoire /etc/named/. Vous ne devrez normalement plus vous en préoccuper. 
6. Commencez vos investigations 

**Exercice 1 :**

Depuis peu, les employés et la direction de WoodyToys se plaignent de ne plus pouvoir consulter Internet.  Vous savez qu'un consultant extérieur est venu travailler sur le serveur DHCP récemment, et soupçonnez donc que le problème vient de là.  Pourrez-vous trouver l'erreur sans consulter la config DHCP ?

# Troubleshooting DHCP 1
Auteur : Lelievre Léo HE202480
Date : 11/11/2025

## 1. Bug Report

**Description :**

Le bug se produit avec un pc Linux version 6.8.0-45-generic lors d'un ping vers un nom de domaine.  
Pour pouvoir refaire ce problème il faut aller en console et faire un ping vers un nom de domaine comme www.google.com.  
Le résultat obtenu est "Temporary failure in name resolution".

## 2. Collecte des symptômes

* ping :  
    - lorsqu'on ping avec une adresse ip publique comme 1.1.1.1 on reçoit bien les paquets en retour sur la machine direction et la machine atelier. J'en déduis que le serveur dhcp a bien fait son travail et m'a donné une adresse ip fonctionnelle
    - sur la machine direction vers www.google.com le résultat souhaité devrait être "64bytes from ... icmp= ...".  
      mais le résultat obtenu est "Temporary failure in name resolution". J'en déduis que le problème viens du résolveur dns.
    - sur la machine atelier il se passe la même chose 
      <img width="900" height="300" alt="Capture d&#39;écran 2025-11-11 185751" src="https://github.com/user-attachments/assets/26dd5f19-3923-4201-a457-6bdcd3f0e848" />  


    
* dig :  
    - lorsqu'on fait dig www.google.com la requête essaye de passer par l'adresse ip 192.168.0.1 qui est celle du serveur dhcp.

**Liste des outils :**

* Wireshark
* ping
* dig

## 3. Identification et description du problème

* Mon bug est le non fonctionnement du resolveur dns lors d'un ping avec un nom de domaine.
* Quand je ping avec une adresse ip cela fonctionne normalement.
* Mais ne fonctionne pas avec un nom de domaine. 
* A ce moment je pensais que le problème venait du résolveur dns. 
* Par la suite j'ai utilisé la commande dig qui me permet de voir l'adresse ip du résolveur dns, sauf que l'adresse ip affichée est celle du serveur dhcp. 
* Le problème vient donc peut-être de la configuration du serveur dhcp qui ne renvoi pas vers la bonne adresse ip pour le résolveur dns.
##  4. Proposition de solution
Dans le fichier dhcpd.conf du serveur dhcp a la ligne :  
option domain-name-servers 192.168.0.1  
il suffit de changer l'ip de 192.168.0.1 en 192.168.0.2. Ensuite pour vérifier si c'etait bien ca le probleme il faut ping www.google.com puis pour etre sur faire un dig www.google.com ou un nslookup  
<img width="500" height="270" alt="Capture d&#39;écran 2025-11-11 201229" src="https://github.com/user-attachments/assets/d521c917-c1b6-468f-83e8-f3e1a40f52b1" />
