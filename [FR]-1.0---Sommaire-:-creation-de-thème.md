# Création de thème pour Sielo
## Introduction 
Bienvenue dans le wiki ! Sielo est un navigateur qui se veut très personnalisable. Ce wiki contient toutes les ressources nécessaires pour créer un thème. 

Un thème peut être réalisé de plusieurs manières : 

- 1) Un thème simple avec uniquement une modification des icônes. 
- 2) Un thème qui part du template de base ou vous pourrez apporter des modifications. 
- 3) Un thème qui part de rien. 

En fonction de ce que vous choisissez, vous devrez lire différentes pages. 

## Sommaire 
1.1 - [La structure](https://github.com/SieloBrowser/SieloBrowser/wiki/%5BFR%5D-1.1---La-structure-:-cr%C3%A9ation-de-th%C3%Aime) 
1.2 - [Les icônes](https://github.com/SieloBrowser/SieloBrowser/wiki/%5BFR%5D-1.2---Les-ic%C3%B4nes-:-cr%C3%A9ation-de-th%C3%A8me) 
1.3 - [Le SSS (Sielo Style Sheet)](https://github.com/SieloBrowser/SieloBrowser/wiki/%5BFR%5D-1.3---Le-SSS-(Sielo-Style-Sheet)-:-cr%C3%A9ation-de-th%C3%Aime) 

# Vieille partie
## introduction
Bienvenue dans ce tutoriel ! Vous allez ici apprendre à créer vos propres themes pour Sielo.
Pour rappel un thème permet de modifier non seulement le bouton flottant, mais aussi l'interface complète que ce soit les icônes ou les forme des onglets, en passant par les couleurs.

Pour vous faciliter la tâche, j'ai créé un template. Je vous conseil très vivement de partir de [cet template](https://feldrise.com/Sielo/Themes/sielo_default.zip) et de le modifier selon vos besoins pour créer vos thèmes, mais vous pouvez tout aussi bien partir de zéro.

## La structure de thèmes
Un thème est en réalité un dossier qui sera ensuite compressé avec un logiciel spécial (appeler sielo-compiler et bientôt directement intégré à Sielo). Toutefois, pour que votre thème fonctionne correctement il faut que ce dossier respecte certaines règles : 
 - Un fichier `main.sss` qui contiendra tout le code CSS minimum de votre thème.
 - Un fichier `theme.info` qui contiendra les infos du thème (nom, description, etc.).
 - Un fichier `theme.png` qui sera le logo de votre thème.
Voilà pour le strict minimum. Mais avec cela votre thème ne pourra pas faire grand chose. C'est pour ça que plusieurs choses peuvent être aussi ajouter : 
 - Les icônes du thème, généralement mises dans un dossier `images`. 
 - Un fichier `index.theme` qui servira à référencer vos icônes pour indiquer à Sielo qu'ils existent. **Ce fichier est obligatoire si vous voulez faire fonctionner vos icônes !**
 - Des fichiers `linux.sss`, `mac.sss` et `windows.sss` si vous voulez ajouter des choses spécifiques aux systèmes d'exploitation à vos thèmes.

## Les icônes
Une particularité des thèmes de Sielo est que même les icônes peuvent être modifiés. Pour cela créer votre icône et ajouter le à votre thème en lui donnant le nom correspondant dans le dossier du thème. On préférera généralement tous les réunir dans un dossier `images` ou même `icons`. 
Par exemple l'icône pour afficher les favoris s'appellera *toujours* `bookmarks.png` et l'icône pour ajouter un favori s'appellera *toujours* `add-bookmark.png`. 

Pour vous aider vous avez bien sûr le template, mais aussi [toutes les icônes du thème par défaut](https://feldrise.com/Sielo/default-icons.zip) et leur nom correspondant. Pour éviter les problèmes et pour vous faciliter la tâche, il est recommandé que toutes ces icônes soit présentent et que vous remplaciez les icônes que vous souhaitez personnaliser par les votre.

Une fois les icônes mises comme vous le souhaitez, vous devrez les référencer dans le fichier `index.theme`. Je vous rassure tout de suite, vous n'aurez pas à les référencer une par une.
Commencer par ajouter ceci au tout début du ficher `index.theme` (en remplacent bien sur les dossiers par les dossiers de vos icônes) : 
```
[Icon Theme]
Name=nom_du_theme
Comment=Une description pour le thème
Directories=images/edit,images/other,images/preferences,images/tabs
```
Ensuite, pour chaque dossier vous devrez rajouter ceci en dessous dans votre fichier `index.theme` : 
```
[chemin/du/dossier]
Size=*taille des icônes (ex : "128")*
Context=Apps
Type=Scalable
MinSize=*taille minimum que peuvent avoir les icônes (je recommande "16")*
MaxSize=*taille maximum que peuvent avoir les icônes (je recommande "128")*
```
Bien sur, vous pouvez prendre modèle sur [le fichier `index.theme`](https://github.com/Feldrise/SieloNavigateur/blob/maynapeh/data/themes/sielo_default/index.theme) du thème par défaut de Sielo.

## l'interface
### généralité
Pour créer votre interface, il vous faudra un minimum de maîtrise du CSS. Bien sûr vous pouvez choisir d'accompagner vos icône avec l'interface par défaut, auquel cas vous pouvez directement prendre le dossier `main.sss` du thème par défaut et les icônes du bouton flottant (qui se trouve à la racine du dossier `image`).
Utiliser le CSS permet donc d'accéder aux éléments grâce à leur ID. Par exemple, De plus, il y a possibilité d'accéder à un élément dans un certain état en rajoutant `:etat`. Par exemple pour modifier un bouton lorsqu'il est appuyer : `:pressed`.
``` css
#objectid:state {
    /* Votre code */
}
```
### propriétés (une liste complète est en rédaction)
Vous avez accès à presque la totalité des propriétés CSS : les margins, Les padding, Les bordures, les couleurs (ainsi que les couleurs de fond et même les images de fond) et d'autres. Vous pouvez utiliser aussi des propriétés spécifique pour les icônes : `sproperty-icon` et `sproperty-iconSize`.
### éléments
Il y a de nombreux éléments personnalisable dans Sielo : 
#### la barre d'onglets 
![Détails des espaces d'onglets 1](https://feldrise.com/Sielo/tutos/themes/tabs-details.jpg)
![Détails des espaces d'onglets 1](https://feldrise.com/Sielo/tutos/themes/tabs-details2.jpg)
`#tabbarwidget` : la barre entière, contenant les onglets et les boutons.

`#tabbarwidget::tab` les onglets, qui peuvent être dans l'état `selected` et `hovere`.

`#tabwidget-button-addtab` pour le bouton d'ajout d'un onglet. Utile pour le redimensionner, mais éviter de changer son icône là.

`#tabwidget-button-preferences`pour le bouton des menus. Utile pour le redimensionner, mais éviter de changer son icône là.

`#tab-icon` pour avoir accès aux propriétés des icônes des onglets.

#### la barre d'adresse
![Détails de la barre d'adresse](https://feldrise.com/Sielo/tutos/themes/addressbar-details.jpg)
`#addressbar-website-icon` l'icône du site web qui se trouve à gauche de la barre d'adresse.

`#addressbar` la barre d'adresse, 

`#addressbar-button-go` le bouton pour charger ce qui se trouve dans la barre d'adresse.

`#addressbar-button-stop` le bouton qui apparaît pour stopper le chargement d'une page.

`#addressbar-button-reload` le bouton qui apparaît pour relancer le chargement d'une page.

#### le bouton flottant
![Détails de la barre d'adresse](https://feldrise.com/Sielo/tutos/themes/floating-button-details.jpg)

Je ne vais pas détailler chaque bouton. Vous pouvez bien sûr là aussi modifier de nombreuses choses : la taille de l'icône, l'icône elle même, l'angle des bords, l'espace entre chaque bouton (individuellement) et même le fond derrière l'icône. Et vous pouvez aussi appliquer des modifications lors du clique sur le bouton. Voici l'exemple de code pour un des boutons de la photo, bien sûr ce n'est qu'un exemple.
``` css
#fbutton-back
{
    sproperty-icon: url(images/back.png);
    sproperty-iconSize: 24px;
    border-radius: 2px;
    margin: 3px;
    background-color: rgb(63, 63, 255);
}
 
#fbutton-back:pressed
{
    background-color: rgb(39, 39, 231);
}
```
Je rappel que les propriétés utilisées ici ne sont pas les seules qui peuvent être appliqués.

## Finalisation et distribution du thème