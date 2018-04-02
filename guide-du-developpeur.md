# Guide du développeur
## Introduction

eXm est une application web de Gestion d'Examen qui est en fait un système réparti. Il a été conçu en HTML 5 avec le framework Bootstrap et la librairie Jquerry pour la partie graphique, en Go Lang avec le framework Iris pour la partie API et enfin avec Firebird comme système de Gestion de Base de données.

## Environnement de développement
Pour pouvoir développer adéquatement l'application eXm, chaque développeur aura besoin des éléments suivants:

1. Compte actif sur [GitHub](https://github.com). Il faut demander à l'administrateur du projet d'ajouter votre compte GitHub comme étant l'un des "__Collaborators__", afin d'avoir accès en lecture et en écriture au dépot du projet. 
1. Il faut installer Go Lang sur la machine de développement, vous pouvez les détails dur l'installation de Go Lang [ICI](https://golang.org/doc/install)
1. Il faut aussi installer le SGBDR Firebird vous trouverez de façon détaillé les information sur l'instalation de Firebird [ICI](https://www.firebirdsql.org/pdfmanual/html/qsg25-installing.html)
1. Bon nombre de dépendances Bootstrap et Jquerry peuvent être trouvées dans le modèle [AdminBSB 1.0.5](https://github.com/gurayyarar/AdminBSBMaterialDesign), il serait donc important de le garder sous la main.


## Pour compiler/interpréter l'application
Pour compiler/interpréter l'application exécuter les étapes ci-dessous

1. Pour la partie Graphique de l'application, toutes les pages sont en extensions html, cela veut dire qu'elles peuvent être interprété en utilisant n'importe quel navgateur, à partir de n'importe quel répertoire.  
1. La partie API doit être placé dans le répertoire "%USERPROFILE%\go\src" de la machine, il est composé d'un ensemble de package tels model, dao et service écrit en Go lang, pour les compiler vous devez naviguer vers le répertoire eXmapi/main à partir d'une invite de commande tel que DOS puis saisir la commande : go build.


## Pour tester l'application
Pour tester l'application exécuter les étapes ci-dessous

1. Modifier les informations de connexion à la base de données qui se trouve dans le fichier : eXmapi\ressource\serveur\db.json
1. Naviguer vers le répertoire eXmapi/main à partir d'une invite de commande tel que DOS puis saisir la commande : go run exmapi.go.
1. Lancer la page index.html de la partie graphique de l'application
