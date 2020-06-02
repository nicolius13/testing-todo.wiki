## Sommaire

- [ helper.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#helperjs)
  - [qs](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--qsselector-scope)
  - [qsa](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--qsaselector-scope)
  - [\$on](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--ontarget-type-callback-usecapture)
  - [\$delegate](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--delegatetarget-selector-type-handler)
  - [\$parent](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--parentelement-tagname)

- [app.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#appjs)
  - [Todo](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--todoname)
  - [setView](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#setview)

## helper.js

Fichier contenant des aides utilisées a travers toute l'application

### - qs(selector, scope)

Retourne un élément sélectionné par son sélecteur CSS (_selector_)

> - arguments:
>   - selector:
>     - le sélecteur CSS de l'élément
>     - type : String
>   - scope:
>     - Le scope de l'élément (document par défaut)
>     - type : String

### - qsa(selector, scope)

Retourne tous les éléments sélectionnés par leurs sélecteurs CSS (_selector_)

> - Arguments:
>   - selector:
>     - le sélecteur CSS des éléments
>     - type : String
>   - scope:
>     - Le scope de l'élément (document par défaut)
>     - type : String

### - \$on(target, type, callback, useCapture)

Ajoute un écouteur d'évenement de _type_ à _target_ qui lance _callback_.
Utilise _addEventListener_

> - Arguments
>   - target:
>     - Element auquel l'évenement est attaché
>     - type : Element
>   - type:
>     - Type d'évenement
>     - type : String
>   - callback:
>     - Function a appeler lors de l'évenement
>     - type : Function
>   - useCapture:
>     - Indique si l'événement de ce type sera distribuéa au listener enregistré avant d'être envoyéa à toute EventTarget
>     - type : Boolean

### - \$delegate(target, selector, type, handler)

Ajoute un écouteur d'évenement de _type_ à toutes les _target_ qui lance _handler_.
Utilise _addEventListener_

> - Arguments
>   - target:
>     - Element auquel l'event est attaché
>     - type : Element
>   - selector:
>     - Selecteur CSS de l'élément ciblé
>     - type : String
>   - type:
>     - Type d'évenement
>     - type : String
>   - handler:
>     - Function a appeler lors de l'évenement
>     - type : Function

### - \$parent(element, tagName)

Retourne le parent de l'_element_ avec le _tagName_ donné

> - Arguments
>   - element:
>     - Element du quel on cherche le parent
>     - type : Element
>   - tagName:
>     - tag de l'élement recherché
>     - type : String

## app.js

Fichier initiant la todo list en elle-même ('_todos-vanillajs_') et attachant la fonction _setView_ aux événement _'load'_ et _'hashchange'_

### - Todo(name)

Initie une nouvelle todo list ayant comme nom _name_. Initie :

- storage
- model
- template
- view
- controller

> - Arguments
>   - name:
>     - Nom de la todo list
>     - type : String

### setView()

Appel la fonction controller.setView()
