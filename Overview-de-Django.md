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

