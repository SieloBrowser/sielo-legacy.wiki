# Création de thème : le SSS (Sielo Style Sheet)
## Définition
Pour créer des thèmes complets, Sielo permet de modifier l'interface grâce à un langage : le SSS. Ce langage est très proche du CSS et support une variété de propriétés, pseudos états et sous contrôles qui permettent de personnaliser l'interface. 

> Le SSS s'utilise vraiment comme du CSS. Il est donc important d'avoir des bases dans ce langage pour se lancer dans le SSS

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

### Liste des sous contrôles 
Il est possible d'accéder à un "sous élément" d'un objet en faisant `#object::sous-contrôle`. Voici la liste des sous contrôles disponibles : 

Sous contrôle | Description 
------------- | -----------
::add-line | Le bouton pour ajouter une ligne d'une `QScrollArea`
::add-page | La surface entre la poignée et le `add-line` d'un `QScrollArea`
::branch | L'indicateur de branche d'un `QTreeView`
::chuck | Le "chuck" d'une QProgressBar
::down-arrow | La flèche vers le bas d'un `QComboBox` ou d'une `QScrollBar`
::down-button | Le bouton en bas d'une `QScrollBar`
::indicator | L'indicateur d'une `QCheckBox`, `QRadioButton` ou un item de `QMenu` cochable
::handle | La poignée d'une `QScrollBar`
::icon | Icône dans un `QMenu`
::item | Élément dans un `QMenu`
::left-arrow | Flèche vers la gauche d'une `QScrollBar`
::menu-arrow | Flèche de menu d'un bouton avec un menu 
::menu-button | Bouton de menu d'un bouton avec un menu
::menu-indicator | Indicateur de menu d'un bouton avec un menu
::right-arrow | Flèche vers la droite d'une `QScrollBar`
::scroller | Scroller d'un `QMenu`
::separator | Separation dans un `QMenu`
::tab | Les onglets des espaces d'onglets
::title | Le titre d'une `QGroupBox`

### List des pseudos états 
La liste des pseudos états peut être trouvée sur [cette page (en anglais)](http://doc.qt.io/qt-5/stylesheet-reference.html#list-of-pseudo-states). 

### Liste des propriétés (anglais) 
La liste des propriétés peut être trouvée sur [cette page (en anglais)](http://doc.qt.io/qt-5/stylesheet-reference.html#list-of-properties). 

## Objets de Sielo

## Objets de Qt
Sielo utilise Qt et donc une variété d'objet propre à ce framework. Vous pouvez donc trouver sur [cette page (en anglais)](http://doc.qt.io/qt-5/stylesheet-reference.html#list-of-stylable-widgets) un grand nombre d'élément personnalisable. 

> Il est toutefois important de noter que Sielo ne les utilise pas tous, et certain sont hérité. 