# � EasyBTS - Système d'Inscription BTS SIO

**EasyBTS** est une application web qui permet aux candidats de s'inscrire en ligne au BTS SIO et aux administrateurs de gérer les candidatures facilement.

*C'est comme un dossier d'inscription papier, mais en ligne et automatisé !*

---

## 📱 Qu'est-ce que cette application ?

EasyBTS vous permet de :
- ✅ **Créer un compte** pour accéder à l'application
- ✅ **Remplir un dossier d'inscription** complet en ligne
- ✅ **Sauvegarder un brouillon** et continuer plus tard
- ✅ **Soumettre le dossier** quand c'est fini
- ✅ **Suivre l'état** de votre candidature (en attente, validé, refusé)
- ✅ **Recevoir des emails** de confirmation et de résultats

**Pour l'administration :**
- ✅ Voir tous les dossiers reçus rapidement
- ✅ Filtrer les candidatures par statut ou par formation
- ✅ Valider ou refuser un dossier
- ✅ Envoyer des messages aux candidats
- ✅ Télécharger les données en Excel

---

## ⚡ Installation Rapide (pour les impatients)

Si vous connaissez déjà l'informatique :

1. **Télécharger** le projet : `git clone https://github.com/i2sbl/inscription.git`
2. **Installer** PHP 8.2, Composer, Node.js et MySQL
3. **Configurer** la base de données (voir `.env.local`)
4. **Lancer** : `php -S 127.0.0.1:8000 -t public/` dans le dossier `inscription`

---

## 🖥️ Installation DÉTAILLÉE (pour débutants)

Votre ordinateur a besoin de **5 logiciels gratuits** : PHP, Composer, Node.js, MySQL et Git.

Si vous avez déjà tous ces logiciels, vous pouvez passer à **"ÉTAPE 2"**.

### ÉTAPE 1 : Préparer l'ordinateur

Votre ordinateur a besoin de cinq logiciels :
- **PHP 8.2** : le "moteur" qui fait tourner l'application
- **Composer** : gestionnaire de paquets PHP
- **Node.js & npm** : pour les ressources frontend
- **MySQL** : la base de données
- **Git** : pour télécharger le code

#### Étape 1a : Installer PHP

**Sur Windows :**
1. Allez sur https://windows.php.net/download/
2. Téléchargez "VS16 x64 Thread Safe" (la plus récente)
3. Décompressez dans `C:\php`
4. Menu Démarrer → "variables d'environnement"
5. Cliquez sur "Modifier variables d'environnement système"
6. Variables d'environnement → Nouveau
7. Nom : `PATH` | Valeur : `C:\php`
8. OK → OK → Redémarrez
9. Cmd : `php -v` pour vérifier ✅

**Sur Mac :**
```bash
brew install php
php -v
```

**Sur Linux (Ubuntu) :**
```bash
sudo apt-get install php php-mysql php-xml php-intl php-curl
php -v
```

#### Étape 1b : Installer Composer

1. Allez sur https://getcomposer.org/download/
2. Téléchargez et installez (acceptez tout)
3. Cmd/Terminal : `composer --version` ✅

#### Étape 1c : Installer Node.js & npm

1. Allez sur https://nodejs.org/
2. Téléchargez la version "LTS"
3. Installez (acceptez "Add to PATH")
4. Redémarrez
5. Cmd/Terminal : `node --version` ✅

#### Étape 1d : Installer MySQL

**Sur Windows :**
1. Allez sur https://dev.mysql.com/downloads/mysql/
2. Téléchargez "ZIP Archive"
3. Décompressez dans `C:\mysql`
4. Cmd administrateur : `cd C:\mysql\bin`
5. `mysqld --install`
6. `net start MySQL`
7. Cmd : `mysql -u root` → `exit` ✅

**Sur Mac :**
```bash
brew install mysql
mysql.server start
mysql -u root
```

**Sur Linux (Ubuntu) :**
```bash
sudo apt-get install mysql-server
sudo service mysql start
mysql -u root
```

#### Étape 1e : Installer Git

1. Allez sur https://git-scm.com/download/
2. Téléchargez et installez (acceptez tout)
3. Redémarrez
4. Cmd : `git --version` ✅

---

### ÉTAPE 2 : Télécharger le projet

#### Option A : Avec Git (recommandé)

1. Ouvrez Cmd/Terminal
2. Naviguez dans le dossier où vous voulez mettre le projet
3. Tapez : `git clone https://github.com/i2sbl/inscription.git easybts`
4. `cd easybts`

#### Option B : Télécharger directement (plus simple)

1. Allez sur https://github.com/i2sbl/inscription
2. Cliquez sur le bouton vert `Code`
3. Cliquez sur `Download ZIP`
4. Trouvez le fichier dans vos téléchargements
5. Clic droit → `Extraire tout`
6. Ouvrez le dossier extrait

---

### ÉTAPE 3 : Installer les dépendances

1. Ouvrez Cmd/Terminal dans le dossier `easybts`
2. Tapez : `composer install`
   - Attendez quelques minutes...
3. Tapez : `npm install @gouvfr/dsfr`

---

### ÉTAPE 4 : Configurer la base de données

1. Ouvrez le fichier `.env` dans le dossier `easybts` (éditeur de texte)
2. Cherchez : `DATABASE_URL=`
3. Remplacez par :
   ```
   DATABASE_URL="mysql://root@127.0.0.1:3306/easybts_db"
   ```
   (Si MySQL a un mot de passe : `DATABASE_URL="mysql://root:password@127.0.0.1:3306/easybts_db"`)
4. Sauvegardez sous le nom `.env.local`
5. Cmd/Terminal dans le dossier `easybts` :
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   mysql -u root -p easybts_db < jeu_donnees.sql
   ```
   (Entrez votre mot de passe MySQL si vous en avez un)

---

### ÉTAPE 5 : Lancer l'application

1. Cmd/Terminal dans le dossier `easybts`
2. Tapez : `php -S 127.0.0.1:8000 -t public/`
3. Vous devez voir : `Listening on http://127.0.0.1:8000`
4. Ouvrez votre navigateur
5. Tapez : `http://127.0.0.1:8000`

**Bienvenue dans EasyBTS !** 🎉

---

## 🚀 Utilisation Facile

### Pour les candidats

**Créer votre premier compte**

1. Cliquez sur `S'inscrire`
2. Remplissez les champs :
   - Identifiant (ex: `votre.email@gmail.com`)
   - Mot de passe (notez-le bien !)
3. Cliquez sur `S'inscrire`
4. Vous pouvez maintenant remplir votre dossier

**Remplir votre dossier d'inscription**

1. Sur le Tableau de Bord, cliquez sur `Nouvelle inscription`
2. Remplissez les sections :
   - Informations personnelles : nom, prénom, date de naissance
   - Adresse : rue, commune, département
   - Responsable légal : coordonnées du parent/tuteur
   - Scolarité : classe, langues, BTS choisi
   - Transport : moyen de transport scolaire
   - Documents : carte Vitale, diplôme, photo, certificat
3. Vous pouvez `Sauvegarder le brouillon` à tout moment
4. Quand tout est rempli, cliquez sur `Soumettre`

**Suivre votre dossier**

1. Cliquez sur `Mon dossier`
2. Vous voyez l'état :
   - ⏳ **En attente** = l'administration regarde votre dossier
   - ✅ **Validé** = vous êtes accepté ! Un email vous l'explique
   - ❌ **Refusé** = malheureusement non. Un message explique pourquoi

### Pour l'administration

**Accéder au panneau admin**

1. Allez sur `http://127.0.0.1:8000`
2. Cliquez sur `Se connecter`
3. Entrez : `admin@fulbert.fr`
4. Mot de passe : `password`

**Voir tous les dossiers**

1. Cliquez sur `Administration` → `Inscriptions`
2. La liste de tous les dossiers s'affiche
3. Filtrez par statut ou par formation si vous voulez

**Traiter un dossier**

1. Cliquez sur un dossier pour voir tous les détails
2. Regardez les documents téléversés (carte Vitale, diplôme, etc.)
3. Décidez : `Valider` ou `Refuser`
4. Ajoutez un message (ex: "Bravo ! Vous êtes accepté")
5. Cliquez sur le bouton vert
6. L'étudiant reçoit un email automatiquement

**Exporter les dossiers**

1. Cliquez sur `Administration` → `Export CSV`
2. Un fichier Excel se télécharge avec tous les dossiers
3. Vous pouvez l'ouvrir dans Excel

---

## 📋 Fonctionnalités Détaillées

### 📝 Inscription et Candidature
- **Créer un compte** : accès sécurisé avec identifiant/mot de passe
- **Remplir le dossier** : formulaire complet et clair
- **Sauvegarder brouillon** : continuer plus tard sans perdre les données
- **Soumettre** : envoyer le dossier quand c'est fini
- **Confirmer** : email de confirmation automatique

### 👤 Suivi de Candidature
- **Consulter l'état** : en attente, validé ou refusé
- **Voir les détails** : accès à tous les documents soumis
- **Recevoir des notifications** : emails automatiques

### 👨‍💼 Gestion Administrative
- **Consulter les dossiers** : liste complète et organisée
- **Filtrer** : par statut, par formation, par année
- **Valider/Refuser** : traiter chaque candidature
- **Ajouter des messages** : communiquer avec les candidats
- **Export CSV** : télécharger les données dans Excel
- **Historique** : voir tous les changements

### 🔒 Sécurité
- Votre mot de passe est **chiffré**
- Toutes vos données sont **sauvegardées** en base
- Seuls **vous** et l'administration pouvez accéder à votre compte
- Les connexions sont **sécurisées**

---

## 🎓 Concepts Simples Expliqués

**Qu'est-ce qu'un "brouillon" ?**
C'est votre travail en cours. Vous pouvez le sauvegarder, fermer l'app, et continuer plus tard. Rien n'est perdu.

**Qu'est-ce qu'un "BTS SIO" ?**
BTS Services Informatiques aux Organisations. Une formation informatique de 2 ans.

**Qu'est-ce que l'état "En attente" ?**
L'administration n'a pas encore regardé votre dossier. Patience !

**Qu'est-ce que l'état "Validé" ?**
Bravo ! Vous êtes accepté. Vous recevrez les informations pour la rentrée.

**Qu'est-ce que l'état "Refusé" ?**
Malheureusement, votre candidature n'a pas été retenue. Un message explique pourquoi.

---

## 💡 Conseils d'Utilisation

✅ **À FAIRE :**
- Notez votre email et mot de passe quelque part de sûr
- Remplissez complètement votre dossier
- Consultez régulièrement l'état
- Remplissez les documents facilement (lisibles, en couleur)
- Gardez une copie de votre dossier

❌ **À NE PAS FAIRE :**
- Partager votre mot de passe
- Oublier votre mot de passe (impossible à récupérer)
- Envoyer des documents flous ou mal scannés
- Laisser quelqu'un d'autre accéder à votre compte
- Presser l'administration pour une réponse plus rapide

---

## 📚 Guide Pas à Pas

### Première Utilisation (Jour 1)

1. **Lancez** l'app : `http://127.0.0.1:8000`
2. **Cliquez** sur `S'inscrire`
3. **Remplissez** vos informations de base (email, mot de passe)
4. **Cliquez** sur `S'inscrire`
5. **Connectez-vous** avec vos identifiants
6. **Cliquez** sur `Nouvelle inscription`
7. **Explorez** le formulaire sans avoir peur

### Utilisation Quotidienne

**Pour continuer un dossier :**
1. Accueil → Se connecter
2. Email + mot de passe
3. Le brouillon se recharge automatiquement

**Pour voir l'état :**
1. Après connexion → `Mon dossier`
2. Regardez la couleur : ⏳ = en attente, ✅ = validé, ❌ = refusé

**Pour soumettre :**
1. Remplissez tout le formulaire
2. Vérifiez que c'est complet
3. Cliquez `Envoyer le dossier`
4. Un email vous confirme

---

## 🆘 Problèmes Courants

### "Impossible de se connecter à la base de données"

**Solution :**
1. Vérifiez que **MySQL est démarré**
2. Windows : Menu Démarrer → Administrateur → `net start MySQL`
3. Mac : Terminal → `mysql.server start`
4. Linux : Terminal → `sudo service mysql start`

### "L'application ne démarre pas"

**Solution :**
1. Vérifiez que **PHP est installé** → Cmd : `php -v`
2. Fermez et rouvrez l'application
3. Redémarrez votre ordinateur

### "Je n'arrive pas à télécharger le projet"

**Solution :**
Téléchargez le ZIP directement depuis GitHub au lieu d'utiliser Git

### "Je ne me souviens plus du mot de passe"

**Solution :**
Créez un nouvel utilisateur avec un nouvel email (il n'y a pas de "Mot de passe oublié")

### "Le port 8000 est déjà utilisé"

**Solution :**
Utilisez un autre port :
```bash
php -S 127.0.0.1:8001 -t public/
```

---

## 👤 Comptes de Test

Vous pouvez tester l'application avec ces comptes :

### Administrateur
- **Identifiant** : `admin@fulbert.fr`
- **Mot de passe** : `password`

### Candidats
- **Candidat 1 (dossier validé)** 
  - Identifiant : `samir.elhassani@test.com`
  - Mot de passe : `password`
  - État : ✅ Validé

- **Candidat 2 (dossier refusé)**
  - Identifiant : `marc.legrand@test.com`
  - Mot de passe : `password`
  - État : ❌ Refusé

- **Candidat 3 (dossier en attente)**
  - Identifiant : `lea.bertrand@test.com`
  - Mot de passe : `password`
  - État : ⏳ En attente

---

## 📞 Besoin d'Aide ?

Si quelque chose ne fonctionne pas :

1. **Fermez l'application** complètement
2. **Redémarrez votre ordinateur**
3. **Réessayez**

Si le problème persiste :
- Consultez la section "Problèmes Courants" au-dessus
- Visitez : https://github.com/i2sbl/inscription/issues
- Contactez l'administrateur de l'application

---

## 🎉 Amusez-vous !

Vous êtes maintenant prêt(e) à vous inscrire ! Remplissez votre dossier tranquillement, n'hésitez pas à poser des questions, et bonne chance ! 

**Bienvenue dans le processus d'admission du BTS SIO !** 📝

---

## 🔧 POUR LES DÉVELOPPEURS

*Cette section est pour les développeurs et étudiants en informatique.*

### Diagramme de Cas d'Usage

Ce diagramme montre tous les acteurs et les fonctionnalités qu'ils peuvent faire :

#### Visiteur (non connecté)
- Consulter l'accueil
- Créer un compte
- Se connecter
- Consulter les formations
- Consulter les documents
- Accéder à l'aide

#### Étudiant (connecté)
- Remplir le dossier d'inscription BTS
- Sauvegarder le brouillon (continuer plus tard)
- Soumettre le dossier definitivement
- Consulter l'état du dossier
- Télécharger les documents PDF
- Consulter les détails de son dossier

#### Administrateur (connecté)
- Voir le tableau de bord
- Voir tous les dossiers
- Filtrer les inscriptions (par statut, par BTS)
- Consulter le détail d'un dossier
- Valider un dossier
- Refuser un dossier
- Envoyer un message à l'étudiant
- Consulter les utilisateurs
- Exporter les dossiers en CSV

**Relations entre les cas d'utilisation :**
- La soumission dépend du remplissage du formulaire
- La validation/refus peut déclencher l'envoi d'un message
- La consultation du détail permet la validation/refus

### Schéma UML de la Base de Données

La base de données est organisée autour de plusieurs entités connectées les unes aux autres :

#### Entité Utilisateur
- **id** : identifiant unique
- **identifiant** : email ou nom unique
- **motDePasse** : mot de passe chiffré
- **role** : ROLE_USER ou ROLE_ADMIN

Relations :
- 1 Utilisateur → N Étudiant
- 1 Utilisateur → 0 ou 1 Admin

#### Entité Etudiant (la plus importante)
- **idEtudiant** : identifiant unique
- **nom, prénom** : informations de base
- **email, téléphone** : coordonnées
- **dateNaissance, sexe** : données personnelles
- **statut** : en_attente, valide, ou refuse
- **draftJson** : sauvegarde du brouillon
- **messageAdmin** : message de réponse de l'admin

Relations :
- 1 Utilisateur → 1 Étudiant (un compte = un dossier)
- 1 Adresse → 1 Étudiant
- 1 Transport → 1 Étudiant
- 1 DocEtudiant → 1 Étudiant
- 1 DossSco → 1 Étudiant
- 1 ResponsableLegal → 1 Étudiant

#### Entité Adresse
- **idAdresse** : identifiant unique
- **rue, ville, commune, département**

Utilisée par : Étudiant (adresse du candidat)

#### Entité ResponsableLegal
- **idRespleg** : identifiant unique
- **nom, prénom, profession**
- **email, téléphone**
- **nomEmp, adresseEmp** : entreprise (optionnel)

Utilisée par : Étudiant (parent ou tuteur)

#### Entité Transport
- **idTransport** : identifiant unique
- **véhicule** : nom de la ligne de transport
- **plaque d'immatriculation**

Utilisée par : Étudiant (moyen de transport scolaire)

#### Entité DossSco (Dossier Scolaire)
- **idSco** : identifiant unique
- **regimeSco** : internat, demi-pensionnaire, externe
- **spécialité** : option choisie
- Relation vers **Scolarite** : classe, LV1, LV2, établissement
- Relation vers **AnneeSco** : année scolaire

#### Entité DocEtudiant (Documents)
- **idDocet** : identifiant unique
- **nomAssSco** : nom de l'assurance scolaire
- **carteVitale, diplôme, photoIdentite, certificatScolarite** : noms des fichiers
- **nSecuSocial** : numéro de sécurité sociale

#### Entité Scolarite (Informations Scolaires)
- **idScolar** : identifiant unique
- **classe** : BTS SIO, première année, etc.
- **LV1, LV2** : langues vivantes
- **établissement** : établissement d'origine

#### Entité AnneeSco (Année Scolaire)
- **année** : année (ex: 2025-2026)
- **intitulé** : libellé
- **dateOuverture** : quand commencent les inscriptions
- **dateFermeture** : quand ferment les inscriptions

#### Relations Principales

```
Utilisateur
    |
    ├─→ Etudiant
            |
            ├─→ Adresse
            ├─→ ResponsableLegal
            ├─→ Transport
            ├─→ DocEtudiant
            ├─→ DossSco
            |       |
            |       ├─→ Scolarite
            |       └─→ AnneeSco
            |
```

**Tout est centré autour d'un Étudiant :**
- Un utilisateur crée un compte
- Cet utilisateur crée un SEUL dossier d'inscription (Etudiant)
- Ce dossier contient tout : adresse, documents, responsable légal, etc.
- L'administration modifie le statut et ajoute un message

---

## 📋 Prérequis

- **PHP** : 8.2 ou supérieur
- **Composer** : 2.0 ou supérieur
- **Node.js** : 16 ou supérieur
- **MySQL** : 5.7 ou supérieur
- **Git** : 2.0 ou supérieur (optionnel)

---

## 🛠️ Installation et Exécution

### Pour démarrer l'application

```bash
# Accéder au dossier
cd inscription

# Lancer le serveur
php -S 127.0.0.1:8000 -t public/

# L'app démarre sur http://127.0.0.1:8000
```

### Pour développer

```bash
# Installer les dépendances
composer install
npm install @gouvfr/dsfr

# Créer la base de données
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate

# Transformer les fichiers frontend
npm run build
# ou en mode watch
npm run watch
```

---

## 📁 Structure du Projet

```
inscription/
├── assets/                    # Fichiers frontend (JS, CSS)
│   ├── app.js
│   ├── controllers/           # Stimulus controllers
│   └── styles/               # Feuilles de style
├── bin/                       # Scripts exécutables
│   └── console
├── config/                    # Configuration Symfony
│   ├── bundles.php
│   ├── routes.yaml
│   ├── services.yaml
│   └── packages/
├── migrations/                # Migrations Doctrine
├── public/                    # Point d'entrée web
│   ├── index.php
│   └── uploads/              # Dossier pour les fichiers
├── src/                       # Code source PHP
│   ├── Controller/            # Contrôleurs
│   ├── Entity/                # Entités (Utilisateur, Etudiant, etc.)
│   ├── Form/                  # Formulaires Symfony
│   └── Repository/            # Repositories Doctrine
├── templates/                 # Templates Twig
│   ├── base.html.twig
│   ├── admin/                 # Pages admin
│   ├── inscription/           # Pages inscription
│   └── email/                 # Emails
├── tests/                     # Tests automatisés
├── var/                       # Fichiers temporaires
│   ├── cache/
│   └── log/
├── vendor/                    # Dépendances Composer
├── composer.json              # Dépendances PHP
├── package.json               # Dépendances Node.js
├── .env                       # Configuration par défaut
├── .env.local                 # Configuration locale
└── README.md                  # Ce fichier
```

---

## �️ Architecture Base de Données Détaillée

### Schéma Visual des Relations

```
┌──────────────────────────────────────────────────────────────────┐
│                      ARCHITECTURE GÉNÉRALE                        │
└──────────────────────────────────────────────────────────────────┘

                           UTILISATEUR
                        (1 compte = 1 personne)
                                |
                  ┌─────────────┼─────────────┐
                  |             |             |
              (PK: id)       (FK)          (contains)
                  |             |             |
           identifiant    role: USER    Etudiant
           motDePasse         |             (1-to-1)
           role           ROLE_USER
                          ROLE_ADMIN

                              |
                    ┌─────────┴──────────┬─────────────┐
                    |                    |             |
                Etudiant            Adresse        Responsable
             (PK: idEtudiant)    (PK: idAdresse)  Légal
                    |                    |        (PK: idRespleg)
           nom, prénom            rue     |       nom, prénom
           email, tel             ville   |       email, tel
           dateNaissance          commune |       profession
           sexe                   dept    |
           statut          (FK)───┘       |
           draftJson                      |
           messageAdmin                 (FK)
                    |
        ┌───────────┼────────┬──────────┐
        |           |        |          |
    Transport    DossSco  DocEtudiant   |
 (PK: idTrans)  (PK: idSco)(PK: idDoc) |
    véhicule     régime     carteVitale|
    immatric     spécialité diplôme     |
                                 |      |
                          ┌──────┴──────┤
                          |             |
                      Scolarite     AnneeSco
                   (PK: idScolar) (PK: année)
                      classe       intitulé
                      LV1, LV2     dateOuv
                      établ        dateFerm
```

### Règles d'Intégrité des Données

#### Constraints (Contraintes)
- **PRIMARY KEY** : chaque table a un identifiant unique
- **FOREIGN KEY** : les relations entre tables sont respectées
- **UNIQUE** : `identifiant` dans Utilisateur (pas 2 comptes identiques)
- **NOT NULL** : les champs obligatoires sont marqués

#### Règles Métier
1. **Un Utilisateur = Un Étudiant** (relation 1:1)
   - Impossible d'avoir 2 dossiers avec le même compte
   - Impossible d'être utilisateur sans avoir un dossier

2. **Un Étudiant a exactement une Adresse**
   - Pas d'adresse vide, l'adresse est obligatoire

3. **Un Étudiant peut avoir 0 ou 1 Responsable Légal**
   - Optionnel (pour les majeurs)

4. **Les Statuts sont limités**
   - `en_attente` : par défaut
   - `valide` : accepté par l'admin
   - `refuse` : rejeté par l'admin

5. **Les Brouillons sont temporaires**
   - Stockés dans `Etudiant.draftJson`
   - Supprimés après soumission finale

### Flux de Transformation des Données

```
ÉTAPE 1 : Création du Compte
┌─────────────────┐   Identifiant
│ Nouvel Utilisateur ──→ Mot de passe
│                 │
└────────┬────────┘
         │ Créé + ROLE_USER
         ▼
    ┌─────────────────┐
    │ Table Utilisateur│
    │  ROLE_USER      │
    └─────────────────┘

ÉTAPE 2 : Création du Dossier
┌────────────────────────────────┐
│ Étudiant remplit :
│ - Infos personnelles    ─→ Étudiant
│ - Adresse               ─→ Adresse
│ - Parent/Tuteur         ─→ ResponsableLegal
│ - Transport             ─→ Transport
│ - Scolarité             ─→ DossSco + Scolarite
│ - Documents             ─→ DocEtudiant
│ Clique "Soumettre"
└────────┬─────────────────────────────┘
         │ Toutes les données validées
         ▼
    ┌────────────────────┐
    │ Étudiant créé      │
    │ statut:en_attente   │
    │ toutes relations   │
    │ prêtes             │
    └────────────────────┘

ÉTAPE 3 : Traitement par Admin
┌────────────────────────────────┐   Regarder tous
│ Admin sur le Dashboard          │   les documents
│ Voir les dossiers filtrés       │   et données
└────────┬────────────────────────┘
         │ Consulte détail dossier
    ┌────┴────┐
    ▼         ▼
 Valider    Refuser
    │         │
    ▼         ▼
  Statut ─→ Email automatique
  valide     au candidat
  Ou
  refuse
```

### Types de Données Utilisés

| Type | Exemples | Utilisation |
|------|----------|-------------|
| **VARCHAR(100)** | nom, prénom, email | Texte court limité |
| **TEXT** | messageAdmin, draftJson | Texte long (messages, JSON) |
| **DATE** | dateNaissance, dateOuverture | Dates sans heure |
| **DATETIME** | createdAt, updatedAt | Dates avec heure |
| **BOOLEAN** | sexe (M/F) | Vrai/Faux |
| **INT** | idEtudiant, idDocet | Nombres entiers |

### Index et Performance

Les index sont créés sur :
- `Utilisateur.identifiant` (recherche rapide à la connexion)
- `Etudiant.utilisateur_id` (lier utilisateur ↔ étudiant)
- `Etudiant.statut` (filtrage par statut)
- `DossSco.annee` (recherche par année)

---

## �🔒 Sécurité

- Mots de passe **hachés** avec bcrypt
- **Validation** de tous les formulaires
- Gestion des **sessions** utilisateur
- Contrôle d'accès basé sur les **rôles** (USER, ADMIN)
- **Protection CSRF** sur les formulaires
- Données **chiffrées** en transit (HTTPS en production)

---

## 📊 Données Techniques

### Rôles Disponibles
- `ROLE_USER` : candidat
- `ROLE_ADMIN` : administrateur

### Statuts de Dossier
- `en_attente` : en cours de traitement
- `valide` : accepté
- `refuse` : refusé

### Années Scolaires
- Gestion des périodes d'ouverture/fermeture
- Limitation des inscriptions par période

---

## 🔧 Technologies Utilisées

- **Framework** : Symfony 7.3
- **Langage** : PHP 8.2
- **Base de données** : MySQL / Doctrine ORM
- **Frontend** : Twig, Stimulus, UX Turbo, DSFR
- **Tests** : PHPUnit
- **Versioning** : Git

---

## 📞 Besoin d'Aide ?

Consultez la documentation Symfony : https://symfony.com/doc/current/index.html

---

## 📝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Forkez le projet
2. Créez une branche : `git checkout -b feature/MaFonctionnalite`
3. Committez : `git commit -m 'Ajout de MaFonctionnalite'`
4. Pushez : `git push origin feature/MaFonctionnalite`
5. Ouvrez une Pull Request

---

## 📄 Licence

© 2026 **EasyBTS** - Tous droits réservés

Cette application a été développée à des fins **éducatives** pour la formation BTS SIO (Services Informatiques aux Organisations).

**Conditions d'utilisation :**
- ✅ Utiliser à titre personnel et pédagogique
- ✅ Modifier le code pour vos besoins
- ❌ Ne pas utiliser commercialement sans permission
- ❌ Ne pas prétendre en être l'auteur original

---

## 📌 Informations de Version

| Élément | Détail |
|---|---|
| **Version Application** | 1.0.0 |
| **Framework** | Symfony 7.3 |
| **PHP** | 8.2+ |
| **SGBD** | MySQL 5.7+ |
| **Date de Création** | Janvier 2026 |
| **Plateforme Cible** | Windows, Mac, Linux |
| **URL GitHub** | github.com/i2sbl/inscription |

---

## ℹ️ À Propos

EasyBTS a été créé comme projet pédagogique pour démontrer :
- ✅ Architecture MVC
- ✅ Conception orientée objet
- ✅ Gestion de base de données
- ✅ Authentification et sécurité
- ✅ Interface web responsive
- ✅ Bonnes pratiques de développement
- ✅ Intégration d'emails

**Objectif :** Fournir une application d'inscription réaliste et complète pour l'apprentissage du développement web Symfony en PHP.

---

**Merci d'utiliser EasyBTS !** 📝

Pour rester à jour, consultez régulièrement le repository GitHub.

*Développé avec ❤️ pour les étudiants en informatique*
