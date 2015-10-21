Les exercices du cours (et son examen final) utilisent tous la même routine technique, résumée ci-dessous. Cette routine sera pratiquée à chaque séance du cours à partir de la seconde.

# 1. Téléchargez les fichiers de l'exercice

Téléchargez l'archive ZIP de l'exercice en suivant [ce lien](https://goo.gl/rf5TQM), puis en cliquant une fois sur l'icône de l'archive, puis en cliquant sur la flèche de téléchargement (“Download”) en haut de l'écran.

# 2. Décompressez l'archive sur votre Bureau

Sur Mac OS X, double-cliquez sur le fichier `.zip`. Sur Windows, faîtes un clic-droit sur le fichier et sélectionnez “Extraire ici”. Déplacez ensuite le dossier qui en résulte sur votre Bureau.

# 3. Sélectionnez ce dossier dans RStudio

Ouvrez RStudio, puis sélectionnez, dans le menu “Session”, l'item “Set Working Directory”, puis “Choose Directory”. Dans la fenêtre qui s'ouvre, sélectionnez le dossier que vous venez de placer sur votre Bureau.

> __Note :__ sur Windows, le dossier apparaîtra vide dans la fenêtre de sélection, même s'il ne l'est pas. Sélectionnez-le quand même.

# 4. Ouvrez le script d'analyse de l'exercice

Dans l'onglet “Files” en bas à droite de votre écran de travail RStudio, cliquez sur le nom du fichier se terminant par `.r`. Un script d'analyse s'ouvrira en haut à gauche de votre écran.

---

Une fois ces quatre étapes accomplies, votre écran de travail ressemblera à ceci :

![](http://i.imgur.com/lZZZ8yv.png)

Pour exécuter du code, il vous suffira désormais de sélectionner les lignes requises dans le script d'analyse, puis d'appuyer sur `Ctrl-Entrée`.

Pour “nettoyer” votre console et gagner en lisibilité, appuyez sur `Ctrl-L` pour en effacer tout le texte.

# Conseils d'exécution

Un script d'analyse s'exécute de la ligne 1 à la dernière ligne. Les lignes commençant par `#` (symbole “dièse”) sont des commentaires que vous pouvez lire pour mieux comprendre le script.

Il y a plusieurs manière d'exécuter un script :

1. Exécuter toutes les lignes en une seule fois : sélectionnez toutes les lignes du script avec `Cmd-A` (Mac OS X) ou `Ctrl-A` (Windows), puis exécutez avec `Ctrl-Entrée`.
2. Exécutez un bloc de code après l'autre : en classe, les scripts seront exécutés en plusieurs fois—par exemple, lignes 1 à 15, puis lignes 16 à 30, etc.

Lorsque vous exécutez du code, celui-ci est reproduit dans votre Console, suivi de ses résultats.

__Si vous avez accidentellement endommagé votre script d'analyse__ (par exemple en appuyant sur `Entrée` au lieu d'appuyer sur `Ctrl-Entrée`, vous pouvez annuler cette modification en appuyant sur `Cmd-Z` (Mac OS X) ou `Ctrl-Z` (Windows), ou en re-téléchargeant les fichiers de l'exercice.

__Si vous avez besoin de corriger une erreur ou de reproduire un résultat__, ré-exécutez votre script depuis le début : par exemple, si vous avez besoin de reproduire à nouveau le résultat de la ligne 77 du script, sélectionnez les lignes 1 à 77, puis appuyez sur `Ctrl-Entrée` pour reproduire l'analyse jusqu'à cette ligne.