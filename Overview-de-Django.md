# Installation

pip install django

# Architecture d'un projet Django

Architecture basée sur le modèle Model Template View
* **Model**: Représente la donnée, Mappe les classes Modèles à la database
* **Templates**: Génère le code HTML/CSS final. Représentation logique uniquement
* **View**: Prend en input les HTTP request et retourne la réponse associée. Ils sont en charge du lien entre les modèles et les views

La bonne pratique dans un projet Django est basée sur **Fat models, Skinny Views**. Ce qui signifie que le code en charge de gérer les données doit être implémenté dans les modèles et un minimum de code doit être présent dans les views.

# Démarrer un projet Django

## Créer un projet avec Django

Pour initialiser un projet Django, il faut se rendre dans le workspace et lancer la commande suivante : 
`django-admin startproject nom_projet`

## Lancer le serveur Django en mode developpement

Pour lancer le serveur Django en phase de dev, utiliser la commande suivante après s'être rendu dans le workspace:
`python manage.py runserver`

Le serveur tournera en permanence et, lorsque des sources sont modifiées, elles sont prises en compte dynamiquement dans le serveur.

## Créer une application

Une web app Django se compose de plusieurs applications (celles-ci doivent être les plus modulaires possibles).
Une application est créée en lançant la commande suivante:
`python manage.py startapp nom_app`

Cette commande va créer, dans chacune des apps ou une migration est nécessaire, un script de migration dans le package migration.

Les apps sont au même niveau que le répertoire projet et doivent être ajoutées dans le fichier _settings.py_ du projet pour être prises en compte.
