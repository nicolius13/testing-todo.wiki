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

- [ store.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#storejs)
  - [Store](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--storename-callback)
  - [find](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--findquery-callback)
  - [findAll](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--findallcallback)
  - [save](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--saveupdatedata-callback-id)
  - [remove](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeid-callback)
  - [drop](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeid-callback)

- [ model.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#modeljs)
  - [Model](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--modelstorage)
  - [create](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--createtitle-callback)
  - [read](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--readquery-callback)
  - [update](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--updateid-data-callback)
  - [remove](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeid-callback-1)
  - [removeAll](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeallcallback)
  - [getCount](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--getcountcallback)

- [ template.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#templatejs)
  - [Template](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--template)
  - [show](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--showdata)
  - [itemCounter](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--itemcounteractivetodos)
  - [clearCompletedButton](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--clearcompletedbuttoncompletedtodos)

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

## store.js

Fichier gérant la sauvegarde des todos

### - Store(name, callback)

Crée un nouveau stockage si il n'y en a pas d'existant

> - Arguments
>   - name:
>     - Nom de la DB utilisé
>     - type : String
>   - callback:
>     - Fonction à lancer lorsque la création du stockage est finie
>     - type : Function

### - find(query, callback)

Trouve un objet dans la 'DB'

> - Arguments
>   - query:
>     - La requète à comparer
>     - type : Object
>   - callback:
>     - Fonction à lancer quand la recherche est finie
>     - type : Function

### - findAll(callback)

Trouve tous les objets dans la 'DB'

> - Arguments
>   - callback:
>     - Fonction à lancer quand la recherche est finie
>     - type : Function

### - save(updateData, callback, id)

Sauvegarde l'_updateData_ dans la 'DB', si non existant crée un nouvel objet. Sinon met à jour l'objet

> - Arguments
>   - updateData:
>     - Data à sauvegarder
>     - type : Function
>   - callback:
>     - Fonction à lancer quand la sauvegarde est finie
>     - type : Function
>   - id:
>     - Id de l'objet à modifier
>     - type : String

### - remove(id, callback)

Supprime l'objet ayant l'_id_ de la 'DB'

> - Arguments
>   - id:
>     - Id de l'objet à supprimer
>     - type : String
>   - callback:
>     - Fonction à lancer quand la suppression est finie
>     - type : Function

### - drop(callback)

Supprime la 'DB' entière

> - Arguments
>   - callback:
>     - Fonction à lancer quand la suppression est finie
>     - type : Function

## model.js

Fichier initiant le model servant à gérer la 'DB'

### - Model(storage)

Initie un nouveau model et lie la 'DB'

> - Arguments
>   - storage:
>     - Référence au stockage coté client
>     - type : Object

### - create(title, callback)

Crée un nouveau model todo

> - Arguments
>   - title:
>     - Titre du todo
>     - type : String
>   - callback:
>     - Fonction à lancer quand la création est finie
>     - type : Function

### - read(query, callback)

Cherche et retourne un model dans la 'DB'.

- Si le _query_ est une String : cherche par Id
- Si le _query_ est un Object : compare pour trouver l'objet

> - Arguments
>   - query:
>     - Requète à trouver/comparer
>     - type : String | Object
>   - callback:
>     - Fonction à lancer quand la recherche est finie
>     - type : Function

### - update(id, data, callback)

Met à jour le model ayant l'_id_ avec les _data_ données

> - Arguments
>   - id:
>     - Id de l'objet à mettre à jour
>     - type : String
>   - data:
>     - Data mis à jour
>     - type : Object
>   - callback:
>     - Fonction à lancer quand la mise à jour est finie
>     - type : Function

### - remove(id, callback)

Supprime le model ayant l'_id_ de la 'DB'

> - Arguments
>   - id:
>     - Id de l'objet à supprimer
>     - type : String
>   - callback:
>     - Fonction à lancer quand la suppression est finie
>     - type : Function

### - removeAll(callback)

Supprime tous de la 'DB'

> - Arguments
>   - callback:
>     - Fonction à lancer quand la suppression est finie
>     - type : Function

### - getCount(callback)

Retourne le nombre de todos

> - Arguments
>   - callback:
>     - Fonction à lancer lorsque l'on a reçu le nombre de todo
>     - type : Function

## template.js

Fichier définisant le template utilisé lors de l'affichage

### - Template()

Définit le template d'affichage par défaut des todos

### - show(data)

Crée un élément HTML `<li>` et le retourne pour le placer dans l'application. Utilise les clés de _data_ pour remplacer les valeurs voulue dnas le template de base

> - Arguments
>   - data:
>     - Objet contenant les clés permettant de créer l'élément
>     - type : Object

### - itemCounter(activeTodos)

Retourne un compteur de combien de todos il reste à achever

> - Arguments
>   - activeTodos:
>     - Nombre de todos actifs
>     - type : Number

### - clearCompletedButton(completedTodos)

retourne la mise à jour du text dans le bouton '_Clear completed_'

> - Arguments
>   - completedTodos:
>     - Nombre de todos actifs
>     - type : Number
