# Analyse de Sécurité Informatique TP3 à TP7

- Theo Mertens (PasRP-Théo) (dès que je modifie quelques choses je save direct, c'est pour ca que j'ai pas mal de commit)
- Barish (baris-ux)
- Akbar (akbarNz)

---

- Utilisation de l'IA pour la mise en forme git et quelques corrections de fautes d'orthographes
- Utilisation de google / Wikipedia pour se documenter sur la plupart des informations mises.


## Introduction : 

Elle est divisée en 6 points :  
- Identifier les biens à protéger  
- Lister les vulnérabilités et menaces pesant sur ces biens  
- Évaluer les risques  
- Choisir et mettre en œuvre des contre-mesures  
- Prévoir les risques résiduels et organiser la réponse aux incidents  
- Évaluer et maintenir les contre-mesures

## Schéma réseau:
![image](https://github.com/user-attachments/assets/fecd0be9-32d8-41b7-8167-c8de848f0c57)

### Explication schéma

Les externes accèdent au VPS avec l'IP publique `54.36.183.49 à travers un pare-feu principal. il filtre les connexions et ne permet que l’accès à certains ports:

- SSH (port 55777)
- HTTP (port 80) / HTTPS (port 443) : accès au site web
- DNS (port 53) : résolution de noms
- Mail (ports 25, 143, 993, 587) : envoi et réception de courriels

Le pare-feu principal bloque toute tentative de connexion non autorisée.

#### Infrastructure du VPS

L’infrastructure repose sur des conteneurs Docker, chacun ayant un rôle bien défini et isolé dans des sous-réseaux dédiés.

##### Réseaux Docker utilisés

- 192.168.160.0 : réseau pour le serveur mail
- 192.168.96.0 : réseau pour le serveur DNS
- 172.21.0.0 : réseau pour les services web

#### Services internes

##### Serveurs mail et DNS

- 192.168.160.2 : conteneur mail
- 192.168.96.2 : conteneur DNS pour la zone `l2-2.ephec-ti.be`

##### Zone Web (DMZ)

Organisation des services web:

- 172.21.0.2 : conteneur nginx
  - Sert d'interface HTTP/HTTPS externe
  - Fait comme un reverse proxy vers PHP
- 172.21.0.3 : conteneur php
  - Traite les requêtes
- 172.21.0.4 : conteneur mariadb
  - Contient la base de données
  - Accessible depuis le conteneur PHP

Deux réseaux Docker spécifiques sont utilisés ici :
- dmz : lie nginx à php
- db_net : lie php à mariadb

#### FireWall

Deux niveaux de pare-feu sont mis en place :

##### Pare-feu principal au niveau du VPS

- Gère l’ensemble du trafic entrant et sortant depuis l'internet

##### Pare-feu interne dans la zone Docker

- Isole la zone Docker du reste du réseau
- Autorise uniquement les flux nécessaires : HTTP/HTTPS vers nginx et la communication interne entre services du sous-réseaux Docker.

---

## 1. Biens à protéger : 
### Physique :
- VPS (serveur virtuel privé) hébergé chez OVH
### Logique :
- La bdd (MariaDB)
- Les mailBox users
### Services :
- Service DNS gérant la résolution de noms de domaine.
- Service Mail.
- Service Web hébergeant l'application principale.

## 2. Vulnérabilités et menaces pesant sur ces biens :

### VPS : 
- les risques : panne matérielle, accès physique pas disponible ou catastrophe naturelle 
- Pas a l'abris de DDoS et au manque de mises à jour
- vulnérable aux attaques par brute force si fail2ban mal configuré

### Base de données :
- Les ports sont exposés : Ports de base de données accessibles depuis l'extérieur ce qui facilite les tentatives d'intrusion.
- Mauvaise Isolation Docker : Conteneurs mal configurés permettant une élévation de privilèges.
- Volumes non sécurisés : Données stockées sans protection adéquate, ce qui peut donner un accès non autorisé.

### Mailbox :
- Volumes non sécurisés : Données mail stockées sans chiffrement.
- Open relay : Serveur mail qui peut-être utilisé pour relayer du spam.
- Mots de passe faible : Mots de passe pas assez robustes ce qui ca facilite les fuites de comptes.

### Service mail :
- Pas de chiffrement : Communications exposant les données à l'interception.
- Mauvaise Configuration : SPF, DKIM et DMARC mal configurés => usurpation d'identité.
- courriers indésirables : liens/pièces jointes malveillants, saturation boîte mail.

### DNS :
- DNS tunneling : Technique permettant de contourner les contrôles réseau via des requêtes DNS.
- Pas de DNSSEC : Vulnérabilité aux attaques d'empoisonnement de cache DNS.
- Transfert de zone n'est pas sécurisé : Possibilité d'obtenir des informations complètes sur la structure DNS.

### Web :
- Mauvais contrôle d’accès : Permissions mal définies pouvant permettre des accès non autorisés.
- Configuration négligée : Paramètres par défaut ou mal optimisés créant des failles de sécurité.
- Logs et alertes absents : Logs insuffisants empêchant la détection et l'analyse des incidents.


## 3. Évaluer des risques : 

| #   | Menace                              | Probabilité | Impact | Risque | Contre-mesure                                                                 |
|-----|-------------------------------------|-------------|--------|--------|--------------------------------------------------------------------------------|
| 1   | Attaque DDoS                        | Faible      | Fort   | Moyen  | Reverse proxy, protection OVH        |
| 2   | Logiciels obsolètes                 | Fort        | Fort   | Fort   | Mises à jour régulières     |
| 3   | Panne matérielle                    | Moyen       | Fort   | Fort   | Sauvegardes                 |
| 4   | Port MariaDB exposé                 | Moyen       | Fort   | Fort   | Configuration du pare-feu, restriction d’accès par IP, isolation réseau       |
| 5   | Comptes mail peu sécurisés          | Fort        | Fort   | Fort   | Politique de mots de passe renforcée, authentification à deux facteurs        |
| 6   | Attaque DoS sur site web            | Moyen       | Moyen  | Moyen  | Limitation du nombre de connexions, cache distribué                           |
| 7   | DNS tunneling                       | Faible      | Moyen  | Faible | Surveillance du trafic DNS, filtrage des requêtes anormales                   |
| 8   | Open relay mail                     | Moyen       | Fort   | Fort   | Configuration restrictive du relais SMTP, authentification obligatoire        |
| 9   | Absence de chiffrement mail         | Fort        | Moyen  | Fort   | Implémentation de TLS pour les communications SMTP                            |
| 10  | Transfert de zone DNS non sécurisé  | Moyen       | Moyen  | Moyen  | Restriction des transferts aux serveurs autorisés uniquement                  
| 11  | Mots de passe faible                | Fort        | Fort   | Fort   | Ajout d'une double authentification, utilisation de mots de passe forts
| 12  | Courriers indésirable               | Fort        | Fort   | Moyen  | Filtre anti-spam
| 13  | absence de dnssec                   | moyen       | Fort   | Fort   | Configuration de DNSSEC
| 14  | fail2ban mal configuré              | Fort        | Fort   | Fort   | Configuration correct des jails
| 15  | SPF, DKIM et DMARC mal configurés   | moyen       | Fort   | Fort   | Configuration correct de SPF, DKIM et DMARC
| 16  | Volumes non sécurisés               | moyen       | Fort   | Fort   | Chiffrement correct des volumes
| 17  | Mauvais contrôle d’accès            | moyen       | Fort   | Fort   | ajout des rôle et permissions aux utilisateurs, authentification
| 18  | Absence de logs et alertes          | Fort        | Fort   | Fort   | ajout de logs détaillés + alerte des évenements suspects.

## 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques :

### VPS : 
Tout d'abord, nous avons les pannes matérielles, accès physique non disponible, catastrophe naturelle. Pour y remedier, la mise en place d'un système de sauvegarde externe, qui sauvegarderait de manière quotidienne les données sur un service de stockage cloud, On peut valider ceci en faisant un test de restauration sur base des données sauvegarder sur le cloud.

Ensuite, on a l'exposition aux attaques DDoS qui peut être contrer en activant la protection anti-DDoS d'ovh et en configurant un reverse proxy Nginx en limitant le débit de connections. On peut valider ceci en simulant plusieurs connections pour voir si la protection est efficace.

Pour finir, les attaques par force brute qui peut se contrer en configurant un UFW et un Fail2ban actif, il consiste en la désactivation de l'accès root direct, changement du port SSH standard, mise en place d'une authentification par clé uniquement et configuration de Fail2ban pour bloquer les adresses IP après plusieurs échecs d'authentification et peut-être valider avec des tests de connections pour voir que cela se bloque bien.

### Web :
Tout d'abord, nous avons les mauvais contrôle d'accès qui se contre a l'aide d'un système d'authentification robuste, en ajoutant des roles et permissions aux utilisateurs et il peut-être valider en testant les différents roles définis.

Ensuite, on a la configuration négligée, dans lequel il faudrait durcir la configuration du serveur web en configurant de manière optimisée un Nginx avec la désactivation de fonctionnalités non essentielles et la restriction de méthodes HTTP autorisées.

Pour finir, l'absence de logs et alertes peut etre un risque important, cela peut se contrer en ajoutant un système de logs détaillés du serveur web et un système d'alerte des évenements suspects. On peut valider ceci en vérifiant régulierement le contenu des logs et en testant les alertes installées.

### Mail :
Tout d'abord, les volumes non sécurisés peuvent etre protegés par le chiffrement de données mail stockées, et on peut vérifier cela grâce a l'état du chiffrement a l'aide de tests de récupération de données depuis un volumes bruts.

Ensuite, la configuration open relay, qui peut-etre contrer a l'aide de restriction du relais SMTP, cela consiste a la configuration du serveur mail pour refuser le relais de messages provenant de sources non authentifiées et aussi grace a la mise en place de listes d'expéditeurs autorisés, et cela peut-être valider grace a des outils de vérification d'open relay.

Pour finir, les mots de passe faibles, il suffit juste de renforcée les mots de passe en utilisant au moins 12 caractères avec complexité (majuscules, minuscules, chiffres, etc). On peut valider ca grâce a des sites qui test la fiabilité des mots de passe.

### DNS :
Pour commencer, on va parler du DNS tunneling, qui se contre a l'aide de surveillance du trafic DNS et filtrage des requêtes anormales, cela consiste a la mise en place d'un système de détection d'anomalies dans les requêtes DNS (taille, fréquence, etc) ainsi qu'un blocage des modèles suspects. Cela se valide grâce a des tests de tentatives de tunneling DNS pour vérifier la détection et le blocage.

Ensuite, l'absence de DNSSEC qui peut etre attenuée grâce a une implémentation progressive de DNSSEC, en configurant la signature DNSSEC pour le domaine principal et validation des entrées DNS signées et se valide avec différents outils du web et des tests de résolution pour confirmer le fonctionnement correct.

Pour finir, le transfert de zone non sécurisé qui se contre a l'aide de restriction et authentification des transferts de zone, cela constiste en la configuration pour limiter les transferts de zone aux serveurs secondaires légitimes avec authentification TSIG, et on peut le valider grace a des tentatives de transfert de zone non autorisées pour vérifier les refus et confirmation des transferts légitimes avec les clés TSIG configurées.

### Base de données :
Pour commencer, on va parler des ports exposés à l'extérieur, on doit contrer ca en rendant les ports de mariaDB non accessible depuis l'exterieur. Pour ce faire nous allons faire la configuration du pare-feu UFW pour bloquer tout accès externe au port MariaDB (3306) et limitation des connexions uniquement aux conteneurs Docker autorisés via des réseaux Docker isolés. On peut verifier cela  à l’aide de scans de ports effectués depuis l’extérieur et de tests de connexion entre conteneurs pour confirmer les restrictions.

Ensuite, la mauvaise isolation Docker, pour contrer cela nous allons utiliser des comptes utilisateurs avec des permissions minimales. Nous allons utiliser le mode read-only pour les systèmes de fichiers quand c'est possible. on peut tester la fiabliter avec des tests de tentatives d'évasion de conteneur.

Pour finir, on a les volumes non sécurisés, on va chiffrer des données au repos, faire des sauvegardes régulières et sécurisées. Pour ce faire nous allons mettre en place du chiffrement des volumes Docker contenant les données MariaDB et configuration de permissions restrictives sur les fichiers de données. Pour le valider il suffit de faire des tests de récupération des données en cas de compromission du conteneur.

## 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident :

Tous les risques ne seront pas identifiés ou contrés, donc il est important d'anticiper les risques résiduels. Ces derniers sont soit des risques identifiés mais non mitigés par des contre-mesures, soit des risques non connus (failles zero-day par ex.). Dans le premier cas, il est important de travailler sur base de reaction et non prévention. Le but est donc de rendre l'impact de cette attaque la moins importante possible.

Deux techniques sont utilisées pour la gestion en cas d'attaque : le RPO et le RTO.

RPO (Recovery Point Objective) : durée maximum de données que l'organisation accepte de perdre lors d'une panne. La définition de cette métrique permettra notamment de définir une politique de backup adéquate.

RTO (Recovery Time Objective) : il s'agira de la durée maximum admissible d'indisponibilité d'un système informatique. Cette durée inclura la détection, l'analyse, la réaction et la mise en œuvre des plans de secours, jusqu'au rétablissement du fonctionnement de la ressource considérée.

Pour notre infrastructure, nous avons du définir 3 niveaux:

- Detection
- Reaction
- Recuperation

Détection : 

Pour pouvoir réagir à une attaque, il faut savoir la détecter. Nous avons mis en place les outils de détection suivants : la centralisation des logs, le système de détection d'intrusion pour surveiller le trafic réseau, monitoring des performances système pour détecter les anomalies et les alertes automatiques en cas d'événements suspects.

Réaction : 

Une fois l'attaque détectée, il faut y réagir, c'est-à-dire l'analyser et tenter et donc arriver à l'arrêter, en y apportant une réponse. Notre procédure de réaction comprend : la procédure d'isolation des systèmes compromis du reste du réseau, l'identification de l'origine et l'étendue de la menace et la communication entre les parties impactées

Récupération : 

Et pour finir la récupération inclut, la restauration des données à partir des sauvegardes chiffrées stockées, la procédure de validation de l'intégrité des systèmes restaurés et une mise en place temporaire de systèmes alternatifs pour les services importants.

## 6. Evaluer et maintenir les contre-mesures :

Le maintien d’un niveau de sécurité élevé passe par différentes actions comme la mise à jour des images Docker afin de corriger les vulnerabilités connus, la surveillance continue des logs et du réseau qui permet la detection d'activités malveillantes ou anormales, les tests périodiques des mécanismes de sauvegarde et restauration cela assure une restauration rapide des données critiques en cas de problemes, et les audits trimestriels des services critiques tels que Mail, Web et DNS, qui permet d'evaluer l'efficacité des controles en place, de detecter de nouvelles vulnérabilités.

Cette demarche permet de rendre la robustesse du service de plus en plus sur de jour en jour.