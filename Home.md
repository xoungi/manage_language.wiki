Installer ce projet chez soi : tout type de public, utilisateur de Windows ou autre.

Télécharger [Xampp](https://www.apachefriends.org/fr/index.html).
L'installer : attention, problèmes de comptabilité avec Skype.

créer un dossier projet ou manage_language ou ce que vous voulez dans C:\xampp\htdocs
copier le contenu de ce repository à l'intérieur. Pour le télécharger, bouton vert dans l'onglet code de ce site, download zip. Une fois téléchargé, dézipper-le, couper (ou coupier) - coller le contenu (l'ensemble des fichiers + dossiers à la racine) à l'endroit indiqué ci-dessus.

Lancer Xampp, Start sur Apache et Mysql. Puis, admin sur Mysql.

Onglet importer, parcourir et choisir le fichier __BDD1.sql --> EXECUTER.
Cela crée la première base de donnée.
Refaire la même manipulation.
Onglet importer, parcourir et choisir le fichier __BDD2.sql --> EXECUTER.
Cela crée la base de donnée de switch.

Ouvrir votre navigateur et taper localhost/nom_du_dossier_choisi

Choisissez la première base de donnée et validez.

Gardez le fichier _BDD1.sql en cas de bug majeur.

Merci pour votre lecture.

------------

Pour les utilisateurs linux, il y a un bug qui empêche la visualisation des vues. Voir Issue (2).

------------

Pour les utilisateurs mac, Xampp fonctionne très bien également sauf si vous prenez la toute dernière version. Il existe le logiciel Mamp, gratuit également. Coupler les deux permet parfois de faire une pause sur l'un et de reprendre sur l'autre lors du développement. Pour Mamp, je crois qu'il y a un mot de passe par défaut sur la base de donnée, voir paragraphe sur windows ci-dessous.

------------

Pour les utilisateurs windows, j'ai testé ce projet sur windows Vista et windows 7. Il n'y a pas d'erreurs majeures hormis celles citées dans issues.
Côté logiciel, j'ai l'avant-dernière version de Xampp également. Pour compléter, il existe sur windows un logiciel du même type qui marche très bien : Ampps. Il permet notamment de faire des noms de domaines fictifs (ex: manage-language.dev).
Seule différence : un mot de passe est spécifié par défaut dans l'installation de mysql (celui-ci est mysql), il faudra modifier tous les fichiers de connexion à la base de donnée. Ceux-ci sont situés dans les dossiers include, et cela concerne également d'autres fichiers tels que l'index (index.php), changer (changer.php) ou ajoutbdd (ajoutbdd.php). - je ne les ai peut-être pas tous cité.

------------

Mis à jour mercredi 7 juin après-midi.

------------

Dernier rajout : sur Windows 8, la version de xampp qui marche du premier coup est celle qui comporte php 5.