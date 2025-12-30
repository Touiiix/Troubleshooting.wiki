**Echéances et modalités** 
* Soumission du rapport initial pour le jeudi 27 novembre
* Soumission des peer reviews pour le jeudi 4 décembre
* Soumission du rapport final pour le jeudi 11 décembre (dans un module de soumission séparé)

**Enoncé des exercices**
Chacun des trois exercices se base sur un réseau similaire au réseau des TPs. 

Dans chaque situation reprise dans les fichiers GNS3 ci-dessous, le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.  A vous d'analyser la situation, de collecter les symptômes pour comprendre le problème puis de corriger les configurations.  

* Situation 1
* Situation 2
* Situation 3  

Le rapport à remettre pour l'exercice que vous aurez choisi doit être rédigé suivant ce [template](https://moodle.ephec.be/mod/url/view.php?id=740780).

**Exercice 1 :**

# Troubleshooting DNS
Auteur : Lelievre Léo HE202480  
Date : 26/11/2025  
Usage des IAGs : Non  
situation 1

## 1. Bug Report
le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise
**Description :**
Le bug se produit sur la simulation GNS3 fournie.  
Il faut :  
* Démarrer les serveurs
* Pour le serveur DHCP se rendre dans le répertoire etc/dhcp et entrer la commande dhcpd -d
* Pour le résolveur DNS se rendre dans le répertoire etc/bind et entrer la commande named -g
lors d'un ping vers un nom de domaine il échoue.  
Pour pouvoir reproduire ce problème il faut aller en console et faire un ping vers par exemple www.google.com  
le résultat de cette commande est "Temporary failure in name resolution"

Voici le schéma repreprésentant la structure réseau analysée :  
<img width="841" height="687" alt="image" src="https://github.com/user-attachments/assets/f1243c7b-813d-47cf-a9db-dce94c15f6ac" />

## 2. Collecte des symptômes
* ping
  - Lorsqu'on ping vers une adresse ip publique comme 1.1.1.1 on reçoit les paquets en retour sur les 2 machines direction et atelier. J'en déduis que le serveur DHCP a fait son travail et m'a bien donné une adresse ip fonctionnelle.
  - Lorsqu'on ping vers un nom de domaine comme www.google.com le résultat souhaité devrait être "64 bytes from ... icmp...". Mais au lieu de ça on obtient "Temporary failure in name resolution". J'en déduis que le problème vient du résolveur DNS.
<img width="653" height="275" alt="image" src="https://github.com/user-attachments/assets/7c41553b-6cb2-4258-8ede-a0e9dd8cb638" />  

  - lorsqu'on regarde sur wireshark on peut voir que la demande DNS est refusée par le serveur  
<img width="1103" height="209" alt="image" src="https://github.com/user-attachments/assets/e9b8eaab-8cae-4437-974d-605c79b4877f" />

* netstat
  - Lors de la commande netstat -nltpu je n'obtiens rien dans le tableau.
* dig
  - Lors de la commande dig @192.168.0.2 www.google.com j'obtiens un status REFUSED et un WARNING: recursion requested but not available. Cela veut dire que j'ai peut etre un problème au niveau des utilisateurs autorisés.
<img width="769" height="474" alt="image" src="https://github.com/user-attachments/assets/565da4b2-fb3f-41d2-ae77-16a60d7ef8b5" />

**Liste des outils :**
* ping
* Wireshark
* netstat
* dig

## 3. Identification et description du problème
* Le serveur DHCP est bien fonctionnel car les ping avec des ip fonctionnent correctement.
* Les ping vers des noms de domaines échouent pourtant le serveur DNS est lancé.
* L'output de `dig @192.168.0.2 www.google.com` pour le serveur DNS avec www.google.com on voit qu'il y a une erreur : le serveur refuse la requete et nous affiche un message indiquant que la récursion n'est pas disponible.

En consultant le fichier de configuration du résolveur DNS /etc/bind/named.conf on se rend compte qu'il manque la mention du réseau 192.168.0.0/24 dans la partie allow recursion  
```
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.1.0/24;
                        127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-validation no;
};
```

##  4. Proposition de solution
Le problème peut etre réglé en ajoutant le réseau 192.168.0.0/24 dans la partie allow-recursion

Pour vérifier si le problème est bien réglé on éffectue les étapes pour réproduire le bug du départ. Ici on ping www.google.com :  
<img width="624" height="119" alt="image" src="https://github.com/user-attachments/assets/19410030-7298-4239-8f9e-120dd1f4dff3" />  

On constate que le ping vers www.google.com est fonctionnel.