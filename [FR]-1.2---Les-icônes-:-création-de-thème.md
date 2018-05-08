# Création de thème : les icônes

La chose la plus évidente que permet les thèmes, c'est la possibilité d'avoir ses propres icônes. Il existe deux manières de faire, soit en aillant des icônes pour le thème quand il est "claire" et leur variante quand le thème est "sombre", soit en aillant une seul fois les icônes ignorant si le thème est sombre ou foncé.

## Les différentes approches
### L'approche "foncé/claire"

Si votre thème supporte la possibilité de laisser l'utilisateur choisir ses couleurs, il peut être intéressant de modifier les icônes si elles sont affichés sur un fond sombre ou sur un fond clair. Pour cela c'est très simple, vous devrez avoir à **à la racine de votre thème** deux dossiers : 

 - un dossier `light` ou vous mettrez les icônes qui s'affichent sur *fond clair*,
 - un dossier `dark` ou vous mettrez les icônes qui s'affichent sur *fond sombre*.

Vous devrez ainsi avoir un fichier `index.theme` **dans chacun de ces deux dossiers**.

### L'approche classique

Vous pouvez aussi n'avoir qu'un seul jeu d'icônes pour tous le thème. Dans ce cas, vous êtes libre de les mettre où vous souhaitez, mais le fichier `index.theme` **devra se trouver à la racine du thème**.

## Le fichier `index.theme`

C'est le fichier qui indiquera à Sielo où chercher vos icônes. Il devra obligatoirement commencer comme ceci : 

```
[Icon Theme]
Name=...
Comment=...
Directories=...
```

Par exemple, pour le thème [firefox-light](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/firefox-like-light/) le fichier commence comme ceci : 

```
[Icon Theme]
Name=Firefox
Comment=FF like theme
Directories=images/edit,images/other,images/preferences,images/tabs,images/titlebar
```

*Le chemin indiqué dans `Directories` commence la où se trouve le fichier `index.theme`.*

## Liste des icônes

Les images utilisés dans la suite de cette partie sont les images du thème par défaut. Les dossiers cités ci dessous ne sont pas fixés mais ce sont ceux utilisés par le thème par défaut (et la plupart des thèmes jusqu'à maintenant), ils sont bien sur configurable dans le `index.theme`.

Dans le dossier racine de votre thème, il vous faut mettre des images qui correspondront aux parties du bouton flottant :

Nom de l'icône | Icône
-------------- | -----
add-bookmark.png | ![add-bookmark.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/add-bookmark.png)
back.png | ![back.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/back.png)
history.png | ![history.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/history.png)
home.png | ![home.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/home.png)
icon.png | ![icon.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/icon.png)
new-tab.png | ![new-tab.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/new-tab.png)
new-window.png | ![new-window.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/new-window.png)
next.png | ![next.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/next.png)
view-bookmarks.png | ![view-bookmarks.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/view-bookmarks.png)

Dans le dossier `edit` il vous faudra mettre les images correspondant aux commandes pour éditer (copier, coller ...) : 

Nom de l'icône | Icône
-------------- | -----
edit-clear.png | ![edit-clear.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/edit/edit-clear.png)
edit-copy.png | ![edit-copy.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/edit/edit-copy.png)
edit-cut.png | ![edit-cut.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/edit/edit-cut.png)
edit-delete.png | ![edit-delete.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/edit/edit-delete.png)
edit-past.png | ![edit-past.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/edit/edit-past.png)
edit-redo.png | ![edit-redo.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/edit/edit-redo.png)
edit-select-all.png | ![edit-select-all.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/edit/edit-select-all.png)
edit-undo.png | ![edit-undo.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/edit/edit-undo.png)

Dans le dossier `other` il y vous faudra mettre toutes les images autres : 

Nom de l'icône | Icône
-------------- | -----
aboutsielo.png | ![aboutsielo.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/aboutsielo.png)
add-bookmark.png | ![add-bookmark.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/add-bookmark.png)
arrow-down.png | ![arrow-down.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/arrow-down.png)
arrow-left.png | ![arrow-left.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/arrow-left.png)
arrow-right.png | ![arrow-right.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/arrow-right.png)
arrow-up.png | ![arrow-up.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/arrow-up.png)
audiocapture.png | ![audiocapture.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/audiocapture.png)
bookmarks.png | ![bookmarks.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/bookmarks.png)
check.png | ![check.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/check.png)
close.png | ![close.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/close.png)
downloads.png | ![downloads.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/downloads.png)
exit.png | ![exit.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/exit.png)
geolocation.png | ![geolocation.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/geolocation.png)
go.png | ![go.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/go.png)
google.png | ![google.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/google.png)
heart.png | ![heart.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/heart.png)
history.png | ![history.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/history.png)
home.png | ![home.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/home.png)
ic_sielo.png | ![ic_sielo.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/ic_sielo.png)
login.png | ![login.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/login.png)
mouselock.png | ![mouselock.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/mouselock.png)
new-window.png | ![new-window.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/new-window.png)
notification.png | ![notification.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/notification.png)
open-file.png | ![open-file.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/open-file.png)
reload.png | ![reload.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/reload.png)
round.png | ![round.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/round.png)
search.png | ![search.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/search.png)
stop.png | ![stop.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/stop.png)
webcam.png | ![webpage.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/webcam.png)
webpage.png | ![webpage.png](https://github.com/SieloBrowser/SieloBrowser/blob/master/data/themes/sielo-default/light/other/webpage.png)