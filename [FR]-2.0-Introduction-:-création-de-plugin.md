# Introduction : création de plugin

Bienvenue sur cette petite suite de tutoriels qui a pour but d'expliquer ce qu'est un plugin pour Sielo et vous apprendre à en réaliser.

## Avant de commencer
> La toute première chose à noter est qu'il existe [un plugin de demo open source et commenté](https://github.com/SieloBrowser/DemoPlugin) qui peut servir de base et aider a la compréhension. 

Il vous faut impérativement savoir que les plugins sont fait en C++. Vous aurez à votre disposition toute la puissance de Qt, mais aussi l'API de Sielo ! Si ni Qt, ni C++ ne vous parle, je vous conseille d'aller apprendre ce merveilleux langage avec un [très bon cours](https://zestedesavoir.com/tutoriels/822/la-programmation-en-c-moderne/) sur Zest de Savoir ou, pour ceux qui n'ont pas peur de l'anglais, avec le livre [C++ primer (5eme edition)](https://www.amazon.com/Primer-5th-Stanley-B-Lippman/dp/0321714113).

## Comprendre la structure
Les plugins de Sielo ont une certaine structure. Il y a les fichiers que vous devrez forcément créé, et ceux qui sont facultatifs. *je partirais du principe que vous utilisez CMake*

#### Les fichiers obligatoire
 - CMakeLists.txt - Ce fichier est utilisé pour le système de build. On en fera une utilisation normale.
 - MyPlugin.hpp - Ce fichier est le fichier principal. C'est un peu comme le main. Vous y mettrez une classe `MyPlugin` qui devra __obligatoirement hérité de `PluginInterface`__ dans laquelle il y aura aussi les informations du plugin comme son nom, une description, la version, etc.
#### Les fichiers facultatifs
 - MyPlugin.qrc - Utilisé pour le système de ressources de Qt.
 - Les autres classes - vous pouvez en créer autant que vous le souhaitez.
 - Les traductions - Nous n'imposons rien.

## Comprendre le fonctionnement des plugins 
> Cette partie résume assez rapidement le fonctionnement des plugins. Chaques points sera revu en détail dans les chapitres suivant. 

Souvent les plugins on besoin d'interagir avec le navigateur. Et pour cela, quoi de mieux que de "discuter" avec le navigateur ? 

Sielo averti tous les plugins lorsque : 
 - une page web est créée​ - Sielo donne alors au plugin un pointeur sur la page 
 - une fenêtre est créée - Sielo donne alors au plugin un pointeur sur la fenêtre
 - la page web veut charger quelque chose - Sielo donne alors au plugin un pointeur sur la page en question, l'URL qui va être chargée, et quelques informations complémentaires.
- Et bien d'autre... 

Et vous pouvez aussi demander à Sielo de vous avertir pour tout événement (clic de la souris, touche du clavier pressée, etc.), Sielo vous fournira alors toutes le informations dont vous aurez besoin (objet d'où l'événement est appelé, le type de l'objet, etc.).

## Et à la fin ?
C'est vrai ça, tout ça c'est bien, mais après ? Et bien, vous pouvez compiler. Vous devriez vous retrouver avec un fichier : 
 - MyPlugin.dll - si vous êtes sur Windows
 - MyPlugin.dynlib - si vous êtes sur macOS / OSX
 - MyPlugin.so - si vous êtes sur Linux

Ensuite, vous n'avez plus qu'à le distribuer ! Si vous le souhaitez, vous pouvez même nous [le soumettre](mailto:admin@feldrise.com) pour qu'il soit présenter sur [notre site](https://sielo.app/fr) ou même peut-être intégré dans les plugins par défaut !