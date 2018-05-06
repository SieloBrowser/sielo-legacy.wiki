# Création de thème : la structure
Un thème est en réalité un dossier qui sera ensuite compressé avec un logiciel spécial (appeler sielo-compiler et bientôt directement intégré à Sielo). Ainsi, on appellera par exemple "racine du thème" la racine du dossier. Toutefois pour que le thème fonctionne correctement il faut que ce dossier respecte certaines règles.

## Les fichiers
Nom du fichier | Importance | Rôle du fichier | Emplacement du fichier
-------------- | ---------- | --------------- | ----------------------
main.sss | **obligatoire** | Contient le code SSS du thème. | *Racine du thème*
windows.sss | **facultatif** | Contient le code SSS du thème spécifique à Windows. | *Racine du thème*
linux.sss | **facultatif** | Contient le code SSS du thème spécifique à Linux. | *Racine du thème*
mac.sss | **facultatif** | Contient le code SSS du thème spécifique à macOS. | *Racine du thème*
theme.info | **obligatoire** | Contient toutes les informations du thème, tel que le nom, l'auteur, etc. | *Racine du thème*
theme.png | **obligatoire** | Icône du thème. | *Racine du thème*
index.theme | **facultatif** | Indique l'emplacement des icônes du thème. | *Racine du thème ou racine des dossiers `light` et `dark`*
`icon`.png | **facultatif** | un icône du thème où `icon` est le nom de l'icône. | *N'importe où sauf à la racine du thème*