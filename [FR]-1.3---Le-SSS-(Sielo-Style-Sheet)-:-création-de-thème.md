# Création de thème : le SSS (Sielo Style Sheet)
## Définition
Pour créer des thèmes complets, Sielo permet de modifier l'interface grâce à un langage : le SSS. Ce langage est très proche du CSS et support une variété de propriétés, pseudos états et sous contrôles qui permettent de personnaliser l'interface. 

## Syntaxe
### Choisir l'élément à personnaliser 
Vous pouvez choisir de personnaliser un élément grâce à *son identifiant* ou *le nom de sa classe C++*. Par exemple, pour personnaliser les boutons de la classe `QPushButton` et la barre d'adresse qui a pour identifiant `addressbar` on fera 

```css
QPushButton {
    /* Personnalisation des boutons */
} 

#addressbar {
    /* Personalisation de la barre d'adresse */
} 
```

Il est aussi possible de ne personnaliser que les éléments enfants d'autres éléments en mettant l'élément enfants après l'élément parent. Par exemple, pour personnaliser uniquement les `QPushButton` des `QDialog` on fera 

```css
QDialog QPushButton {
    /* Personnalisation des boutons des dialogues */
} 
```

## Objets de Sielo

## Objets de Qt