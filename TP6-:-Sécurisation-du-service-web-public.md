<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TP6 : Sécurisation du service web public</h1>
<h2>2. Sécurisation serveur</h2>
<h3>3. Sécurisation des données</h3>
<h4>3.1. Isolation de la base de données</h4>
<h5>Modifications effectuées</h5>
<p><strong>Séparation par réseaux Docker :</strong></p>
<ul>
<li>Le conteneur <code>mariadb</code> (DB) est uniquement rattaché au réseau <code>db_net</code> (IPv4 : 172.21.0.3)</li>
<li>Le conteneur <code>php</code> est connecté aux deux réseaux (<code>dmz</code> et <code>db_net</code>) afin de servir l'application web et d'accéder à la DB</li>
<li>Le conteneur <code>nginx</code> est uniquement sur le réseau <code>dmz</code>, empêchant tout accès direct à la base de données</li>
</ul>
<p>Configuration dans <code>docker-compose.yml</code> (web) : voir fichier docker-compose.yml</p>
<h5>Procédure de validation</h5>
<p><strong>Test depuis le conteneur nginx :</strong></p>
<ul>
<li>Un ping vers mariadb échoue ✗ (isolation confirmée)</li>
</ul>
<p><strong>Test depuis le conteneur php :</strong></p>
<ul>
<li>Le ping vers mariadb réussit ✓ (accès autorisé)</li>
</ul>
<h4>3.2. Configuration d'un utilisateur non privilégié</h4>
<h5>Modifications effectuées</h5>
<ul>
<li><strong>Création de l'utilisateur non privilégié</strong> via le fichier <code>user.sql</code></li>
<li><strong>Configuration de résolution DNS</strong> : utilisation du fichier <code>my-resolve.cnf</code> pour désactiver la résolution des noms</li>
<li><strong>Montage du volume</strong> <code>my-resolve.cnf</code> dans le docker-compose</li>
<li><strong>Sécurisation des credentials</strong> : utilisation d'un fichier <code>.env</code> pour éviter d'afficher les mots de passe en clair</li>
</ul>
<h5>Procédure de validation</h5>
<p><strong>Vérification des privilèges :</strong></p>
<ul>
<li>L'utilisateur peut exécuter <code>SELECT</code> ✓</li>
<li>L'opération <code>INSERT</code> est refusée ✗ (privilèges limités confirmés)</li>
</ul>
<h4>3.3. Backup de la base de données</h4>
<h5>Procédure de backup</h5>
<p>Dans le fichier <code>docker-compose.yml</code>, nous déclarons un <strong>volume externe</strong> monté sur <code>/var/lib/mysql</code>, où est stockée la base de données.</p>
<p><strong>Caractéristiques :</strong></p>
<ul>
<li>La directive <code>external: true</code> indique que ce volume est géré en dehors de Docker Compose</li>
<li>Le volume existe déjà sur l'hôte</li>
<li><strong>Avantage</strong> : Même si nous supprimons et reconstruisons le conteneur, les données contenues dans ce volume seront conservées</li>
</ul>
<h4>3.4. Logs de la base de données</h4>
<h5>Accès aux logs</h5>
<p><strong>Commande :</strong></p>
<pre><code class="language-bash">docker logs [id du docker mariadb]
</code></pre>
<p>Cette commande permet d'afficher les logs en temps réel du conteneur MariaDB pour le monitoring et le débogage.</p>
<hr>
<h2>4. Sécurisation des communications avec HTTPS</h2>
<h3>4.1. HTTPS via un certificat auto-signé</h3>
<h4>4.1.1. Génération du certificat auto-signé avec OpenSSL</h4>
<p><strong>Génération effectuée</strong> avec les outils OpenSSL standard.</p>
<h5>❓ Question : Analyse du certificat par le navigateur</h5>
<p><strong>Problématique identifiée :</strong>
Le certificat auto-signé n'étant pas validé par une autorité de certification reconnue, le navigateur affiche une alerte indiquant que la connexion n'est pas sécurisée.</p>
<p><strong>Explication :</strong></p>
<ul>
<li>Le certificat n'est pas digne de confiance</li>
<li>L'authenticité du site ne peut pas être garantie</li>
<li>Cela met en évidence l'importance des autorités de certification (CA) dans l'écosystème PKI</li>
</ul>
<h4>4.1.2. Configuration de Nginx en HTTPS pour le virtualhost www</h4>
<h5>Configuration HTTPS</h5>
<p><strong>Fichier <code>nginx.conf</code> :</strong></p>
<ul>
<li>Utilise un certificat et une clé fournis par Let's Encrypt</li>
<li>Garantit l'authenticité du site</li>
<li>Les directives <code>ssl_certificate</code> et <code>ssl_certificate_key</code> pointent vers les fichiers de certificat</li>
<li><strong>Redirection automatique</strong> : les serveurs configurés sur le port 80 redirigent automatiquement les requêtes HTTP vers HTTPS</li>
</ul>
<p><strong>Résultat :</strong> Toutes les connexions se font de manière sécurisée.</p>
<h3>4.2. Obtention d'un certificat Let's Encrypt pour le site www</h3>
<h4>Configuration et validation</h4>
<h5>❓ Questions d'analyse des logs</h5>
<p><strong>Examen des logs <code>/var/log/letsencrypt/letsencrypt.log</code> :</strong></p>
<p>Les éléments suivants devaient être identifiés :</p>
<ul>
<li>Les trois challenges ACME proposés par Let's Encrypt</li>
<li>Le token utilisé</li>
<li>La configuration nginx temporaire utilisée par certbot pour répondre au challenge</li>
<li>L'URL où se trouve le token sur le serveur nginx</li>
<li>La composition du certificat reçu</li>
<li>L'emplacement des fichiers du certificat et de la clé privée générées par certbot</li>
</ul>
<blockquote>
<p><strong>Note :</strong> Les logs temporaires ne sont plus disponibles suite à un redémarrage récent.</p>
</blockquote>
<h5>Modifications de la configuration nginx</h5>
<p><strong>Changements apportés :</strong></p>
<ul>
<li>Ajout des clés SSL</li>
<li>Ouverture du port 443</li>
</ul>
<h5>Validation du certificat</h5>
<p><strong>Vérifications effectuées :</strong></p>
<ul>
<li>Le site web possède un certificat signé par Let's Encrypt</li>
<li>Le certificat est accepté par le navigateur</li>
<li>Examen avec OpenSSL : identification des champs de signature du CA dans les "Signature Algorithm"</li>
</ul>
<h5>Problématique du second Virtual Host</h5>
<p><strong>Site concerné :</strong> <code>blog.l2-2.ephec-ti.be</code></p>
<p><strong>Problème identifié :</strong>
Avec un certificat ne couvrant que <code>www</code>, le sous-domaine <code>blog</code> n'est pas compris dans la couverture certificat.</p>
<p><strong>Solution proposée :</strong>
Utilisation d'un certificat wildcard pour couvrir à la fois :</p>
<ul>
<li><code>www.l2-2.ephec-ti.ephec.be</code></li>
<li><code>blog.l2-2.ephec-ti.ephec.be</code></li>
</ul>
<h3>4.3. Obtention manuelle d'un certificat wildcard pour le domaine</h3>
<h4>Validation du certificat wildcard</h4>
<p><strong>Preuve de fonctionnement :</strong>
On peut observer sur le certificat la présence du caractère <code>*</code> devant <code>.l2-2.ephec-ti.be</code>, ce qui confirme l'utilisation du wildcard.</p>
<p><strong>Avantage :</strong> Ce certificat couvre tous les sous-domaines du domaine principal.</p>
<hr>

</body></html><!--EndFragment-->
</body>
</html>