# 📚 EasyBTS - Système d'Inscription BTS SIO

## Qu'est-ce que cette application ?

EasyBTS est une **application web** qui permet aux candidats de s'inscrire en ligne au BTS SIO et aux administrateurs de gérer les candidatures.

**Pour les candidats :**
- Créer un compte
- Remplir un formulaire d'inscription
- Sauvegarder son travail avant de finir
- Soumettre le dossier complet
- Suivre l'état de la candidature

**Pour l'administration :**
- Voir tous les dossiers reçus
- Filtrer et chercher des candidatures
- Valider ou refuser un dossier
- Télécharger les données en Excel
- Envoyer des messages aux candidats

---

## Comment ça marche ?

1. Un candidat ouvre son navigateur (Chrome, Firefox, Safari, Edge)
2. Il tape l'adresse de l'application (ex: `http://mon-ordinateur:8000`)
3. Il arrive sur la page d'accueil
4. Il peut créer un compte ou se connecter
5. Il remplit le formulaire d'inscription en ligne
6. L'application enregistre ses données dans un serveur
7. L'administrateur peut voir les dossiers et les valider

---

## Avant de commencer : ce qu'il faut installer

Vous aurez besoin d'installer **5 logiciels gratuits** sur votre ordinateur.

Si vous avez déjà tous ces logiciels, vous pouvez passer à la section **"Étape 1"**.

### 1. Installer PHP

**Qu'est-ce que c'est ?** PHP est le langage que l'application utilise.

**Sur Windows :**
1. Allez sur https://windows.php.net/download/
2. Téléchargez la version "Thread Safe" (la plus récente, ex: 8.2)
3. Décompressez le fichier téléchargé dans `C:\php`
4. Ouvrez le menu Démarrer et tapez "variables d'environnement"
5. Cliquez sur "Modifier les variables d'environnement système"
6. Cliquez sur "Variables d'environnement"
7. Cliquez sur "Nouveau" (dans la partie "Variables utilisateur")
8. Tapez `PATH` dans le nom et `C:\php` dans la valeur
9. Cliquez sur "OK" plusieurs fois
10. Redémarrez votre ordinateur
11. Ouvrez l'Invite de Commande (menu Démarrer > cmd) et tapez : `php -v`
12. Vous devez voir un numéro de version (ex: PHP 8.2.0)

**Sur Mac :**
1. Installez Homebrew (si pas encore : https://brew.sh)
2. Ouvrez le Terminal et tapez : `brew install php`
3. Tapez : `php -v` pour vérifier

**Linux (Ubuntu) :**
1. Ouvrez le Terminal et tapez : `sudo apt-get install php php-mysql php-xml php-intl`
2. Tapez : `php -v` pour vérifier

### 2. Installer Composer

**Qu'est-ce que c'est ?** Composer est un gestionnaire de paquets pour télécharger les librairies PHP que l'application utilise.

**Sur Windows, Mac et Linux :**
1. Allez sur https://getcomposer.org/download/
2. Téléchargez "Composer-Setup.exe" (Windows) ou suivez les instructions pour Mac/Linux
3. Installez-le (acceptez tous les paramètres par défaut)
4. Ouvrez l'Invite de Commande (Windows) ou Terminal (Mac/Linux) et tapez : `composer --version`
5. Vous devez voir un numéro de version

### 3. Installer Node.js et npm

**Qu'est-ce que c'est ?** Node.js et npm permettent de télécharger les ressources frontend (images, styles).

**Sur Windows, Mac et Linux :**
1. Allez sur https://nodejs.org/
2. Téléchargez la version "LTS" (la plus stable)
3. Installez-la (acceptez tous les paramètres par défaut, cochez "Add to PATH")
4. Redémarrez votre ordinateur
5. Ouvrez l'Invite de Commande (Windows) ou Terminal (Mac/Linux) et tapez : `node --version`
6. Vous devez voir un numéro de version (ex: v18.0.0)

### 4. Installer MySQL

**Qu'est-ce que c'est ?** MySQL est une base de données où sont stockées tous les dossiers d'inscription.

**Sur Windows :**
1. Allez sur https://dev.mysql.com/downloads/mysql/
2. Téléchargez "Windows (x86, 64-bit), ZIP Archive"
3. Décompressez-le dans `C:\mysql`
4. Ouvrez l'Invite de Commande en tant qu'administrateur
5. Tapez : `cd C:\mysql\bin`
6. Tapez : `mysqld --install`
7. Tapez : `net start MySQL` pour démarrer le service
8. Tapez : `mysql -u root` pour vérifier (vous devez voir `mysql>`). Tapez `exit` pour quitter.

**Sur Mac :**
1. Installez Homebrew (si pas encore : https://brew.sh)
2. Ouvrez le Terminal et tapez : `brew install mysql`
3. Tapez : `mysql.server start`
4. Tapez : `mysql -u root` pour vérifier

**Sur Linux (Ubuntu) :**
1. Ouvrez le Terminal et tapez : `sudo apt-get install mysql-server`
2. Tapez : `sudo service mysql start`
3. Tapez : `mysql -u root` pour vérifier

### 5. Installer Git

**Qu'est-ce que c'est ?** Git permet de télécharger et de gérer le code source.

**Sur Windows :**
1. Allez sur https://git-scm.com/download/win
2. Téléchargez et installez (acceptez tous les paramètres par défaut)
3. Ouvrez l'Invite de Commande et tapez : `git --version`
4. Vous devez voir un numéro de version

**Sur Mac :**
1. Ouvrez le Terminal et tapez : `brew install git`

**Sur Linux (Ubuntu) :**
1. Ouvrez le Terminal et tapez : `sudo apt-get install git`

---

## Étape 1 : Récupérer le code de l'application

1. Choisissez un dossier où vous voulez mettre l'application (ex: `C:\Mes Documents\inscription`)
2. Ouvrez l'Invite de Commande (Windows) ou Terminal (Mac/Linux)
3. Navigez jusqu'à ce dossier. Par exemple :
   - **Windows** : `cd C:\Mes Documents`
   - **Mac/Linux** : `cd ~/Documents`
4. Tapez : `git clone https://github.com/Wilou-36/Inscription easybts`
5. Le code va se télécharger dans un dossier nommé `easybts`
6. Tapez : `cd easybts`

---

## Étape 2 : Installer les dépendances

1. L'Invite de Commande doit être ouverte dans le dossier `easybts`
2. Tapez : `composer install`
3. Attendez que ça finisse (ça peut prendre quelques minutes)
4. Puis tapez : `npm install @gouvfr/dsfr`

---

## Étape 3 : Configurer la base de données

1. L'Invite de Commande doit être ouverte dans le dossier `easybts`
2. Tapez : `copy .env .env.local` (Windows) ou `cp .env .env.local` (Mac/Linux)
3. Ouvrez le fichier `.env.local` avec un éditeur de texte (Notepad, Visual Studio Code, etc.)
4. Cherchez la ligne qui dit `DATABASE_URL=`
5. Remplacez-la par : `DATABASE_URL="mysql://root@127.0.0.1:3306/easybts_db"`
   (Si vous avez mis un mot de passe pour MySQL, écrivez : `DATABASE_URL="mysql://root:votre_mot_de_passe@127.0.0.1:3306/easybts_db"`)
6. Sauvegardez le fichier
7. Retournez à l'Invite de Commande et tapez : `php bin/console doctrine:database:create`
8. Tapez : `php bin/console doctrine:migrations:migrate` et appuyez sur "y"
9. Tapez : `mysql -u root -p easybts_db < jeu_donnees.sql` (mettez votre mot de passe si vous en avez un)

---

## Étape 4 : Démarrer l'application

1. L'Invite de Commande doit être ouverte dans le dossier `easybts`
2. Tapez : `php -S 127.0.0.1:8000 -t public/`
3. Vous devez voir : `Listening on http://127.0.0.1:8000`
4. Ouvrez votre navigateur (Chrome, Firefox, Safari, Edge)
5. Tapez dans la barre d'adresse : `http://127.0.0.1:8000`
6. Vous devez voir la page d'accueil

---

## Comment utiliser l'application

### En tant que candidat

1. **Accueil** : Vous arrivez sur la page d'accueil avec deux boutons
2. **Créer un compte** (si c'est votre première fois) :
   - Cliquez sur "Créer un compte"
   - Entrez un identifiant (ex: votre email)
   - Entrez un mot de passe
   - Cliquez sur "Créer un compte"
3. **Se connecter** (si vous déjà un compte) :
   - Cliquez sur "Se connecter"
   - Entrez votre identifiant et mot de passe
   - Cliquez sur "Se connecter"
4. **Remplir le dossier** :
   - Une fois connecté, cliquez sur "Nouvelle inscription"
   - Remplissez les informations : nom, prenom, adresse, etc.
   - Vous pouvez cliquer sur "Sauvegarder le brouillon" pour arrêter et continuer plus tard
   - Quand c'est fini, cliquez sur "Envoyer le dossier"
   - Un email de confirmation vous est envoyé
5. **Suivre le dossier** :
   - Vous pouvez à tout moment cliquer sur "Mon dossier" pour voir l'état
   - Vous verrez "En attente", "Validé" ou "Refusé"

### En tant qu'administrateur

**Comptes de test pré-chargés :**
- Identifiant : `admin@fulbert.fr`
- Mot de passe : `password`

1. **Se connecter** :
   - Allez sur `http://127.0.0.1:8000`
   - Cliquez sur "Se connecter"
   - Entrez `admin@fulbert.fr` et `password`
2. **Voir les dossiers** :
   - Une fois connecté, cliquez sur "Administration"
   - Vous voyez la liste de tous les dossiers
3. **Filtrer** :
   - Vous pouvez filtrer par statut (en attente, validé, refusé)
   - Vous pouvez filtrer par formation (BTS SIO, etc.)
4. **Voir un dossier complet** :
   - Cliquez sur un dossier pour voir tous les détails
5. **Valider ou refuser** :
   - En bas du dossier, cliquez sur "Valider" ou "Refuser"
   - Tapez un message (ex: "Bravo ! Vous êtes accepté")
   - Cliquez sur "Confirmer"
   - Un email est automatiquement envoyé au candidat
6. **Télécharger les données** :
   - Cliquez sur "Exporter en CSV"
   - Un fichier Excel se télécharge avec tous les dossiers

---

## Comptes de test

Vous pouvez tester l'application avec ces comptes pré-chargés :

### Administrateur
- **Identifiant** : `admin@fulbert.fr`
- **Mot de passe** : `password`

### Candidats
- **Candidat 1 (dossier validé)** 
  - Identifiant : `samir.elhassani@test.com`
  - Mot de passe : `password`
  - État : Validé ✓

- **Candidat 2 (dossier refusé)**
  - Identifiant : `marc.legrand@test.com`
  - Mot de passe : `password`
  - État : Refusé ✗

- **Candidat 3 (dossier en attente)**
  - Identifiant : `lea.bertrand@test.com`
  - Mot de passe : `password`
  - État : En attente ⏳

---

## Besoin d'aide ?

### L'application ne démarre pas
1. Vérifiez que MySQL est démarré
2. Vérifiez que le port 8000 n'est pas utilisé
3. Vérifiez que vous êtes bien dans le dossier `easybts`
4. Essayez de redémarrer votre ordinateur

### Je vois une erreur "Connection refused"
1. Ouvrez l'Invite de Commande comme administrateur (Windows)
2. Tapez : `mysql -u root` pour vérifier que MySQL est démarré
3. Si ça ne marche pas, MySQL n'est pas lancé. Redémarrez-le :
   - **Windows** : `net start MySQL`
   - **Mac** : `mysql.server start`
   - **Linux** : `sudo service mysql start`

### Je ne vois pas mes données
1. Vérifiez que vous avez bien tapé : `php bin/console doctrine:migrations:migrate`
2. Vérifiez que vous avez bien tapé : `mysql -u root -p easybts_db < jeu_donnees.sql`
3. Recommencez ces deux commandes

### Je ne me souviens plus du mot de passe
Vous pouvez réinitialiser les données de test en retapant :
```bash
mysql -u root -p easybts_db < jeu_donnees.sql
```
Tous les comptes seront réinitialisés avec le mot de passe : `password`

---

## Questions supplémentaires ?

Consultez la documentation Symfony : https://symfony.com/doc/current/index.html


### Erreurs de Migration
**Symptôme** : Les migrations échouent

**Solutions** :
```bash
# Réinitialiser complètement
php bin/console doctrine:database:drop --force
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

-----

## 9\. 📝 Contribution et Licence

### Contribution
Les contributions sont les bienvenues ! Pour contribuer :
1. Forkez le projet
2. Créez une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Committez vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Pushez vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

### Licence
Ce projet est développé dans le cadre du Lycée Fulbert pour la gestion des inscriptions au BTS SIO.

-----

## 10\. 📞 Support

Pour toute question ou problème :
- Consultez la documentation Symfony : https://symfony.com/doc/current/index.html
