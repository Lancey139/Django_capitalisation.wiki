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
