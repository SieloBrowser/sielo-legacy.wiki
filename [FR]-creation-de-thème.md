# Création de thème pour Sielo
## La structure de thèmes
Un thème est en réalité un dossier qui sera ensuite compressé avec un logiciel spécial (appeler sielo-compiler). Toutefois, pour que votre thème fonctionne correctement, il faut que ce dossier respecte certaines règles : 
 - Un fichier `main.sss` qui contiendra tout le code CSS minimum de votre thème.
 - Un fichier `theme.info` qui contiendra les infos du thème (nom, description, etc.).
 - Un fichier `theme.png` qui sera le logo de votre thème.
Voilà pour le strict minimum, mais avec ça votre thème ne pourra pas faire grand chose. C'est pour ça que plusieurs choses peuvent être aussi ajouter : 
 - Les icônes du thème, généralement mises dans un dossier `images`. 
 - Un fichier `theme.index` qui servira à référencer vos icônes pour indiquer à Sielo qu'ils existent. **Se fichier est obligatoire si vous voulez faire fonctionner vos icônes !**
 - Des fichiers `linux.sss`, `mac.sss` et `windows.sss` si vous voulez ajouter des choses spécifiques aux systèmes d'exploitation à vos thèmes.

## Les icônes
Une particularité des thèmes de Sielo est que même les icônes peuvent être modifiés. Pour cela c'est très simple, créer votre icône et ajouter la à votre thème en lui donnant le nom correspondant ; par exemple l'icône pour afficher les favoris s'appellera *toujours* `bookmarks.png` et l'icône pour ajouter un favori s'appellera *toujours* `add-bookmark.png`. Pour vous aider, voici [toutes les icônes du thème par défaut](https://feldrise.com/Sielo/default-icons.zip) et leur nom correspondant. Pour éviter les problèmes et pour vous faciliter la tâche, il est recommandé que toutes ces icônes soit présentent et que vous remplaciez les icônes que vous souhaitez personnaliser par les votre.