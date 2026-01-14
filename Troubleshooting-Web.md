**Echéances et modalités** 
* Soumission du rapport final pour le 15 janvier 2026

**Enoncé des exercices**
1. Commencez par démarrer votre machine virtuelle de Labo GNS3. 
1. Télécharger le fichier GNS3 correspondant à chaque exercice depuis la machine hôte.
1. Copier-coller le fichier sur le bureau de votre machine virtuelle. (Le drag & drop devrait fonctionner. Si pas, configurer VMWare afin que cela soit faisable). Alternative : Récupérez le fichier sur Moodle depuis la VM elle-même. 
1. Une fois le projet disponible sur le bureau de la machine virtuelle, double-cliquez dessus pour lancer GNS3.
1. Lancez l'ensemble des machines grâce au bouton démarrer (petit triangle vert).
1. Assurez-vous que les serveurs DHCP, SOA et DNS sont bien démarrés. 
1. Pour réparer les répertoires éventuellement perturbés par le portage du labo, vous pouvez utiliser le script "repair-config.sh" disponible dans le répertoire /etc/apache2. 
1. Démarrer ensuite Apache et commencez votre troubleshooting.  
 
**Tips :**

N'hésitez pas à exploiter les outils de debugging vus au cours.
N'oubliez pas de vérifier si les services sont bien lancés
Utilisez "links" pour vérifier l'accessibilité de vos pages sans oublier d'indiquer le http:// dans l'URL consultée.  
Ne regardez surtout pas les configs tant que vous n'avez pas trouvé l'erreur sur base des outils de debugging! 
Situation Web 1 : 

[[ Fichier .gns3project ]](https://moodle.ephec.be/pluginfile.php/927756/mod_book/chapter/129011/Labo-Admin-I-2024-Troubleshooting-Web-1.gns3project)



**Situation Web 1 :**

# Troubleshooting Web
Auteur : Lelievre Léo HE202480  
Date : 14/01/2026  
Usage des IAGs : Non  
situation 1

## 1. Bug Report
_L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même! . Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?_
**Description :**
Le bug se produit sur la simulation GNS3 fournie.  
Il faut :  
* Démarrer les serveurs  
* Pour le serveur DHCP se rendre dans le répertoire etc/dhcp et entrer la commande dhcpd -d  
* Pour le résolveur DNS se rendre dans le répertoire etc/bind et entrer la commande named -g  
* Pour le SOA se rendre dans le répertoire de base (root@soa) entrer la commande named  
* Pour le serveur web il faut entrer la commande apache2ctl start  

Lors de la commande links vers www.woodytoys.lab on tombe bien sur la page principale.  
<img width="825" height="579" alt="image" src="https://github.com/user-attachments/assets/93fc4a9e-09ba-4c3f-9011-8225a1187196" />

Mais lors de la commande links vers blog.woodytoys.lab on tombe sur la même page principale  
<img width="820" height="586" alt="image" src="https://github.com/user-attachments/assets/473fcf20-516d-4344-98cc-dd9ed659f4dc" />

Pour pouvoir reproduire ce problème il faut aller en console et faire la commande links blog.woodytoys.lab  
le résultat de cette commande est l'affichage de la page principale du site au lieu du blog

Voici le schéma repreprésentant la structure réseau analysée :  
<img width="841" height="687" alt="image" src="https://github.com/user-attachments/assets/f1243c7b-813d-47cf-a9db-dce94c15f6ac" />

## 2. Collecte des symptômes
* ping  
  - Lorsqu'on ping vers une adresse ip publique comme 1.1.1.1 on reçoit les paquets en retour sur les 2 machines direction et atelier. J'en déduis que le serveur DHCP a fait son travail et m'a bien donné une adresse ip fonctionnelle.
  - Lorsqu'on ping vers un nom de domaine comme www.google.com on recois bien les ping en retour.
<img width="819" height="592" alt="image" src="https://github.com/user-attachments/assets/93c677f8-b6f6-4aee-9fe7-6420e44d5588" />  

  - lorsqu'on regarde sur wireshark on voit un probleme dans la requete HTTP on a le SYN, SYN ACK mais le ACK ne se lance jamais.  
<img width="1602" height="635" alt="image" src="https://github.com/user-attachments/assets/d9bc572a-371e-4bdc-800d-2cd03b334451" />

* netstat  
  - Lors de la commande netstat -nltp sur le serveur web on vois que le serveur écoute sur le port 80 et 8000.

**Liste des outils :**
* ping : sert a vérifier si une ip est joignable depuis notre machine
* Wireshark : analyse le trafic réseau  
* netstat : permet de voir l'état des réseaux et des ports sur la machine  
* links : est comme un navigateur web mais sans interface graphique  

## 3. Identification et description du problème
* Le serveur DHCP est bien fonctionnel car les ping avec des ip fonctionnent correctement.
* Les ping vers des noms de domaines fonctionne également.
* lors de l'analyse de la trace wireshark on voit que la requete http sur le port 80 ne fonctionne pas.

on peut donc supposer que le port a mal été configuré quelque part.  

Avec la commande apache2ctl -S on peut voir que blog.woodytoys.lab est configuré sur le port 8000. Lorsque on fait la commande links elle utilise le port 80 donc on n'obtiens pas le blog.
En consultant le fichier de configuration du serveur web /etc/apache2/named.conf on se rend compte que le site blog.woodytoys.lab est configuré sur le port 8000 et non sur le port 80.  
```
<VirtualHost *:8000>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.

        ServerName blog.woodytoys.lab

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/blog/

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/blog/error.log
        CustomLog ${APACHE_LOG_DIR}/blog/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet

```

##  4. Proposition de solution
Le problème peut etre réglé en modifiant le port 8000 et le remplacer par le port 80

Pour vérifier si le problème est bien réglé on éffectue les étapes pour réproduire le bug du départ. Ici on utilise links "http://blog.woodytoys.lab" :  
<img width="870" height="768" alt="image" src="https://github.com/user-attachments/assets/2e347e10-a1c6-4c56-b112-74cf4ae04888" />  

On constate que le blog s'affiche correctement.  
<img width="805" height="573" alt="image" src="https://github.com/user-attachments/assets/265e4bef-9192-45df-88b3-13c7710e84e5" />
