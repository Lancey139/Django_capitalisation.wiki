Ils contiennent le code HTML. Ils sont appelés par les views pour être envoyés au navigateur.

# Gestion du code htlm et css

Les templates sont contenus dans des djangos app.
La bonne pratique est de créer un dossier templates dans l'app puis de créer un dossier nom de l'app.
Par exemple pour l'app player on aura : player/templates/player/home.html 

Pour afficher dans un template une variable et ainsi la montrer à l'utilisateur, la syntaxe est la suivante:
There are currently {{ ngames }} games in the database

Le ngames est une variable Django qui va pouvoir être remplacée par le code.
Cela est réalisé via le fichier views.py associée dans la méthode en charge du rendu du template via la fonction render.

Dans le code html, certains attributs existe de base comme par exemple user.username

Par ailleurs, il est aussi possible de faire des boucles for dans ce code HTML via la commande 
`{% for l_game in games %}`

	`<li>Game {{l_game.id}}: {{l_game.first_player}} vs {{l_game.second_player}} </li>`

`{% endfor %}`

Pour ajouter le css on se met pas dans template car le template lui est utile pour le code HTML dynamique
Le code statique css doit donc aller dans un nouveau dossier appelé static/nom_app
Dans l'onglet static, au lieu de taper le code css, il faut aller sur ce site http://www.initializr.com/

Les templates et les fichiers static (css, js, images) peuvent être placés en dehors des app (toutes les apps utilisant les mêmes contenus static).
Pour cela 2 solutions : 
	• Soit on fait une app juste pour les contenus statiques
	• Soit on créé 2 dossiers qui contiennent les templates et les contenus statiques

La structure du template est toujours la même : 
Templates/nomapp/fichier.html

Dans les 2 cas, il faudra indiquer les chemins dans settings.py :

`STATICFILES_DIRS = [`
        `os.path.join(BASE_DIR,"static")`
    `]`

`TEMPLATES = [`
    `{`
        `'BACKEND': 'django.template.backends.django.DjangoTemplates',`
        `'DIRS': [os.path.join(BASE_DIR, "templates")]`
`}`

Pour se référer au static file dans les templates {% load staticfiles %}
Pour un fichier css en particulier : 
<link href="{% static 'player/style.css' %}" rel="stylesheet">
Les images marchent de la même manière

On peut aussi avoir des html qui héritent d'un html de base via la commande {% entends "base.html" %}

Dans le parent, on définit des blocks de code qui seront remplacés par le code du html enfant.

# Gestion des forms

