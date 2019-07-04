# Gérer la database

## Gestion des migrations

Les champs de la database sont associés à des modèles  classe qui héritent de Model Django) : lorsque le modèle évolue, il faut mettre à jour la database.
Pour cela des scripts de migrations sont en charge de le faire automatiquement cependant, en fonction de la complexité des classes à stocker, il faudra faire a la main ces scripts.

Dans Django, pour observer la présence de ces scripts puis les faire tourner, il faut taper les commande suivantes:
`Python manage.py showmigrations`
`Python manage.py migrate`

Apres avoir créer les models dans les applications il faut faire tourner cette commande qui va permettre de scanner les modèles et de savoir ce qu'il manque pour MAJ la database.
`Python manage.py makemigrations` ( OBLIGATOIRE )

Apres avoir créé et vérifié les scripts de migration, un peu vérifier le code sql qui sera généré via la commande ( FALCUTATIF)
`Python manage.py sqlmigrate nom_app nom_script_migration`

Pour effectuer la migration de la base sur toutes les apps, on tape )
`Python manage.py migrate `

Afin que les objets apparaissent de manière plus explicite dans le site, il faut ajouter le __str__ dans tous les models de données.

## Gestion des liens en Data Bases
Liens entre les modèles dans la database sont expliqués au lien [suivant](https://docs.djangoproject.com/fr/2.2/topics/db/aggregation/).

# API de la database

On peut faire des queries direct via un bash pour manager la database via
`Python manage.py shell`
_Importer les models que l'on veut manager_
`Models1.objects.all()` permet par exemple d'afficher la liste des instances présentent avec ce modèle.
`Models1.objects.filter(status='F')` permet de voir tous les models 1 de status F.
On peut faire des .get mais ne retourne que 1 objet c'est le filter qui renvoie une liste.

Un autre exemple
`Game.objects.filter(second_player__username="alice") `
Dans cet exemple le second_player est un champs de Game met le username est un champs de second player. Via le __ on peut s'adresser aux champs de l'objet user en passant par le Game.

QuerySet sont des "lazyset". Ça veut dire que tant qu'on a pas besoin de l'info, le code SQL qui va derrière n'est pas exécuté et la base n'est pas interrogée. 
Celle-ci sera interrogée que lorsque l'information doit ressortir par exemple lorsqu'on affiche la variable.
Tant qu'on a pas besoin de l'info on exécute pas le code et on stocke le SQL le problème c'est que ça peut poser des pbs de perfs que l'on verra plus tard.

On peut aussi via cette API créer des nouveaux objets en database (ne pas oublier de faire le .save() pour l'enregistrer en DB)

**La bonne pratique est d’implémenter des modèles de QuerySet (qui hérite de models.QuerySet) qui permettent de manager les datas.**

Dans ces modèles on va définir des méthodes qui vont sélectionner des datas sets en fonction des besoins
Dans la classe managée, ajouter cette ligne `objets = GamesQuerySet.as_manager()` on override le manager par défaut.

Remarque : pour faire des ou avec la fonction filter 
`filter(Q(first_player=user) | Q(second_player=user)  )` on peut aussi utiliser ~ pour NOT et & pour &

On peut dans les modèles surcharger la méthode .save() pour exécuter du code chaque fois qu'un objet d'un certain type est save.

On peut aussi filtrer des listes via la fonction différence dans un data set.