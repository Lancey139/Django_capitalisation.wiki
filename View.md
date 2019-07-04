Le fichier _view.py_, présent dans chaque application Django est en charge de recevoir les requests venues du navigateur et de leur adresser des réponses contenant le code HTML. Les vues sont l'interface entre les modèles et les templates.

Il y a 2 façons de créer des vues sont via des fonctions ou via des classes. Dans les 2 cas, lorsqu'une vue est crée, elle doit être mappée via le dictionnaire `urlpatterns` du fichier _urls.py_. A chaque nouvel url ajouté, on renseigne en paramètre de la méthode `path()` ou `url()` la string correspondant à l'url à entrer dans le navigateur, le nom de la fonction en charge de générer la vue (si c'est une classe, une instance de la classe avec la méthode `.to_view()`), et un paramètre `name` permettant d'identifier la page par un nom lors des appels à cette page dans le code. Utiliser des noms rend le code plus robuste en cas de changement du chemin de l'URL.

Exemple d'url avec paramètre (cas le plus complexe).

`url(r'mon_url/(?P<id>\d+)/$', ma_fonction_view, name="mon_nom_de_page") `

Dans ce cas précis, l'url prend un paramètre. Le code HTML permettant de générer ce lien sera

`<a href="{ url 'mon_nom_de_page' id=objet.id }"> `


# Via une fonction
Créer une fonction prenant en paramètre request et retournant un code HTML (HttpResponse).

# Via une classe