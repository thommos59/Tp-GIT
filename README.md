# Tp-GIT

## Partie 1 Labo0 : Initialisation et bases locales

## 1.1. Installation et vérification de Git:

Tout d’abord, je commence par vérifier ce qui existe sur la machine:

```jsx
apt update
```

et ensuite je mets à jour avec: 

```jsx
apt upgrade 
```

Je télécharge ensuite GIT: 

```jsx
apt install -y git
```

Puis je vérifie que la version sois la bonne après l’installation: 

```jsx
git —version 
```

En l'occurrence la version installée est la: “git version 2.39.2” (donc la version attendue.)

![image.png](images/image.png)

## 1.2. Configuration de l'identité utilisateur

Je configure ensuite mon “identité” sur git avec mon prénom, nom et adresse mail (celle reliée à mon compte GitHub) avec les commandes suivantes: 

```jsx
git config --global user.name "Prenom Nom"
git config --global user.email "Adresse mail"
```

Pour vérifier la mise en place de cette configuration utilisateur, j’utilise la commande suivante: 

```jsx
git config --list
```

Elle affiche donc mon prénom, nom et mon adresse mail.

![image.png](images/image%201.png)

## 1.3. Création du répertoire et initialisation du dépôt

Je vais maintenant créer le dossier de travail “siosisr” 

L'exécution de `git init` transforme ce répertoire classique en dépôt Git en générant le dossier caché `.git`, qui contient la base de données interne du versioning. je m’assure ensuite que la branche principale est bien nommée `main` conformément aux bonnes pratiques actuelles. 

Pour cela j’utilise les commandes suivantes: 

```jsx
mkdir ~/siosisr
cd ~/siosisr
git init
git branch -M main
```

![image.png](images/image%202.png)

## 1.4. Intégration des fichiers initiaux et premier commit

Pour intégrer les fichiers du moodle j’ai installé “vsftpd” sur ma machine virtuelle, autorisé la connexion ssh en root. Et j’ai ensuite utilisé FileZilla sur ma machine physique pour me connecter à ma machine virtuelle. J’ai deposé les fichiers téléchargés sur ma machine physique dans le dossier “siosisr” de ma machine virtuelle. 

![image.png](images/image%203.png)

Je crée ensuite le fichier de documentation `README.md`. Pour enregistrer ces fichiers dans l'historique, deux étapes sont nécessaires :   

1. Le passage en zone d'indexation (*staging area*) avec `git add`.   

2. L'enregistrement définitif (*commit*) avec un message explicite via `git commit`.

Pour cela j’utilise les commandes suivantes: 

```jsx
echo "# Projet SIO SISR" > README.md
git add README.md
git commit -m "Initial commit : ajout du README"
```

Vérification de l'historique :

```jsx
git log
```

![image.png](images/image%204.png)

## 1.5. Gestion des exclusions avec `.gitignore`

 Certains fichiers (fichiers temporaires, journaux d'événements, mots de passe) ne doivent pas être versionnés. Le fichier `.gitignore` permet de définir des motifs d'exclusion pour que Git ne suive pas ces éléments.

Pour cela j’utilise les commandes suivantes: 

```jsx
echo "*.log" > .gitignore
git add .gitignore
git commit -m "Ajout du fichier .gitignore pour ignorer les fichiers .log”
```

![image.png](images/image%205.png)

![image.png](images/image%206.png)

## 1.6. Test d'exclusion d'un fichier journal (`control.log`)

Afin de valider l'efficacité de la règle d'exclusion, je crée un fichier de test `control.log` et tente d'ajouter l'intégralité des fichiers modifiés au staging:

Pour cela, j’utilise les commandes suivantes:

```jsx
 touch control.log
 git add .
 git status
```

![image.png](images/image%207.png)

La commande `git status` indique que l'arbre de travail est propre  et ne liste pas `control.log` dans les fichiers non suivis. Le fichier `.gitignore` remplit donc parfaitement son rôle.

## 1.7. Création de la version stable (Release 1.0.0 via tag)

Un tag (ou étiquette) permet de marquer un commit spécifique dans l'historique afin d'identifier une version livrable ou stable sans créer de branche supplémentaire.

Pour cela, j’utilise les commandes suivantes: 

```jsx
git tag 1.0.0
git tag 
```

La commande `git tag` liste bien la référence `1.0.0` pointant sur le commit actuel.

![image.png](images/image%208.png)

## Partie 2 Lab1 : Création de la branche `feature1` et modification d'`index.html`

## 2.1. Création et basculement sur la branche `feature1`

 La branche principale (`main`) doit rester stable et fonctionnelle. Pour développer une nouvelle fonctionnalité ou apporter des modifications sans perturber le code existant, on isole le travail dans une branche secondaire.

Pour cela, j’utilise la commande suivante:

```jsx
git checkout -b feature1
```

(L'option `-b` permet de créer la branche et de basculer immédiatement dessus en une seule action).

![image.png](images/image%209.png)

Je peux vérifier avec la commande: 

```jsx
git branch
```

![image.png](images/image%2010.png)

 La commande affiche `* feature1` en vert, confirmant que l'espace de travail est désormais positionné sur cette nouvelle branche. 

## 2.2. Modification de `index.html` et validation du commit

Je modifie le code source sur la branche de travail pour y intégrer les informations d'identité demandées. Cette modification est ensuite envoyée en staging puis validée dans l'historique propre à `feature1`. 

Pour cela, j’utilise la commande suivante: 

```jsx
nano index.html
```

![image.png](images/image%2011.png)

```jsx
git add index.html
git commit -m "feature1: ajout du nom et prenom dans index.html"
```

Vérification :

```jsx
git log -1
```

**Résultat attendu :** Le commit est bien enregistré au sommet de l'historique de la branche `feature1`.

## 2.3. Fusion (*merge*) de `feature1` vers `main` et suppression de la branche

 La fonctionnalité étant terminée et testée, je réintègre les modifications dans la branche principale `main` à l'aide de la commande `git merge`. Une fois la fusion effectuée, la branche temporaire est supprimée pour conserver un dépôt propre et lisible. 

Pour cela, j’utilise les commandes suivantes:

```jsx
git checkout main
git merge feature1
git branch -d feature1
```

Git réalise une fusion dite « Fast-forward » (avance rapide) car aucun changement concurrent n'avait eu lieu sur `main`. La commande `git branch -d` confirme la suppression : `Deleted branch feature1`

![image.png](images/image%2012.png)

## 2.4. Préparation du conflit : modification sur la branche

 Afin d'étudier le comportement de Git face à un conflit, je créer une nouvelle branche `fix5` et modifie le fichier `script.sh`.

Pour cela, j’utilise les commandes suivantes: 

```jsx
git checkout -b fix5
echo "echo 'Correction du bug via la branche fix5'" > script.sh
git add script.sh
git commit -m "fix5: modification corrective du script"
```

![image.png](images/image%2013.png)

vérification avec la commande: 

```jsx
cat script.sh
```

La commande affiche bien la version issue de la branche “fix5”:

![image.png](images/image%2014.png)

## 2.5. Préparation du conflit : modification concurrente sur `main`

 Sans intégrer `fix5`, je retourne sur la branche `main` et modifie la même ligne du fichier `script.sh` avec une information divergente. Les deux branches possèdent désormais des historiques divergents portant sur un même bloc de code. 

Pour cela, j’utilise les commandes suivantes:

```jsx
git checkout main
echo "echo 'Version officielle sur la branche main'" > script.sh
git add script.sh
git commit -m "main: mise a jour concurrente de script.sh"
```

![image.png](images/image%2015.png)

## 2.6. Tentative de fusion et constat du conflit

Lorsque l'on ordonne à Git de fusionner `fix5` dans `main`, l'algorithme constate que la même ligne a été modifiée de deux manières incompatibles. N'ayant pas la capacité de décider seul quel code est légitime, Git interrompt l'opération automatique et passe en état de conflit.  

Pour vérifier cela, j’utilise la commande suivante:

```jsx
git merge fix5
```

constat obtenu: 

![image.png](images/image%2016.png)

## 2.7. Résolution manuelle du conflit et validation

Git insère des balises de conflit textuelles directement dans le fichier (`<<<<<<< HEAD`, `=======`, `>>>>>>> fix5`). L'administrateur ou développeur doit ouvrir le fichier, supprimer les balises et réécrire le contenu définitif souhaité.

Pour cela j’utilise la commande suivante:

```jsx
nano script.sh
```

![image.png](images/image%2017.png)

Nettoyer le fichier pour ne conserver que la ligne finale validée:

![image.png](images/image%2018.png)

Une fois enregistré, je signale la fin du conflit en ajoutant le fichier et en créant le commit de fusion dédié :

Pour cela, j’utilise les commandes suivantes:

```jsx
git add script.sh
git commit -m "Merge branch 'fix5' : resolution du conflit sur script.sh"
git branch -d fix5
```

![image.png](images/image%2019.png)

Vérification: 

```jsx
git status
```

L'arbre de travail redevient propre (*working tree clean*) et la branche `fix5` est supprimée: 

![image.png](images/image%2020.png)

## Partie 3 Lab2 : Déport distant sur GitHub et authentification SSH

## 3.1. Création du compte et du dépôt distant sur GitHub

 Afin d'héberger le code source et permettre le travail collaboratif, un service de forge logicielle distant est utilisé. Un nouveau dépôt vierge nommé `siosisr` est créé sur GitHub. 

Pour cela, je vais donc (sur ma machine physique) me connecter a mon compte github et ensuite créer un dépot nommé: siosisr. 

![image.png](images/image%2021.png)

## 3.2. Génération d'une paire de clés SSH sur la machine Debian

GitHub n'accepte plus les mots de passe de compte en ligne de commande pour les opérations de push/pull. L'authentification par clé asymétrique SSH (clé privée conservée sur la machine, clé publique déposée sur GitHub) assure une liaison sécurisée sans saisie de mot de passe. 

Pour cela, j’utilise la commande suivantes: 

```jsx
ssh-keygen -t ed25519 -C "adresse mail"
```

 La commande génère deux fichiers dans `~/.ssh/` : `id_ed25519` (clé privée) et `id_ed25519.pub` (clé publique).

![image.png](images/image%2022.png)

## 3.3. Ajout de la clé publique sur le compte GitHub

Pour que GitHub autorise notre machine Debian à envoyer du code, nous devons lui transmettre l'empreinte publique générée.

Affiche le contenu de ta clé publique sur la console Debian :

Pour cela, j’utilise la commande suivante:

```jsx
cat ~/.ssh/id_ed25519.pub
```

![image.png](images/image%2023.png)

Il faut ensuite copié l'intégralité du texte affiché (commençant par `ssh-ed25519` et finissant par  email).

Sur GitHub : allez dans **Settings** ( profil en haut à droite) > menu de gauche **SSH and GPG keys** > bouton **New SSH key**.

Donnez un titre (ex: `Debian-Proxmox`), collez la clé dans le champ **Key**, puis cliquez sur **Add SSH key**.

![image.png](image%2024.png)
