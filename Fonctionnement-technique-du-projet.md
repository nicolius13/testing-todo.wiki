## helper.js

Fichier contenant des aides utilisées à travers toute l'application

### - qs(selector, scope)

Retourne un élément sélectionné par son sélecteur CSS (_selector_)

| Arguments | Type   | Description                                 |
| --------- | ------ | ------------------------------------------- |
| selector  | String | le sélecteur CSS de l'élément               |
| scope     | String | Le scope de l'élément (document par défaut) |

### - qsa(selector, scope)

Retourne tout les éléments sélectionnés par leurs sélecteurs CSS (_selector_)

| Arguments | Type   | Description                                 |
| --------- | ------ | ------------------------------------------- |
| selector  | String | le sélecteur CSS des éléments               |
| scope     | String | Le scope de l'élément (document par défaut) |

### - \$on(target, type, callback, useCapture)

Ajoute un écouteur d'évenement de _type_ à _target_ qui lance _callback_.
Utilise _addEventListener_

| Arguments  | Type     | Description                                                                                                     |
| ---------- | -------- | --------------------------------------------------------------------------------------------------------------- |
| target     | Element  | Element auquel l'évenement est attaché                                                                          |
| type       | String   | Type d’événement                                                                                                |
| callback   | Function | Fonction a appeler lors de l’événement                                                                          |
| useCapture | Boolean  | Indique si l'événement de ce type sera distribué au listener enregistré avant d'être envoyé à toute EventTarget |

### - \$delegate(target, selector, type, handler)

Ajoute un écouteur d’événement de _type_ à toutes les _target_ qui lance _handler_.
Utilise _addEventListener_

| Arguments | Type     | Description                            |
| --------- | -------- | -------------------------------------- |
| target    | Element  | Element auquel l'évenement est attaché |
| selector  | String   | Sélecteur CSS de l'élément ciblé       |
| type      | String   | Type d’événement                       |
| handler   | Function | Fonction a appeler lors de l’événement |

### - \$parent(element, tagName)

Retourne le parent de l'_element_ avec le _tagName_ donné

| Arguments | Type    | Description                          |
| --------- | ------- | ------------------------------------ |
| element   | Element | Élément du quel on cherche le parent |
| tagName   | String  | tag de l’élément recherché           |

## app.js

Fichier initiant la todo list en elle-même ('_todos-vanillajs_') et attachant la fonction _setView_ aux événement _'load'_ et _'hashchange'_

### - Todo(name)

Initie une nouvelle todo list ayant comme nom _name_. Initie :

- storage
- model
- template
- view
- controller

| Arguments | Type   | Description         |
| --------- | ------ | ------------------- |
| name      | String | Nom de la todo list |

### setView()

Appel la fonction [controller.setView()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--setviewlocationhash)

## store.js

Fichier gérant la sauvegarde des todos

### - Store(name, callback)

Crée un nouveau stockage si il n'y en a pas d'existant

| Arguments | Type     | Description                                                 |
| --------- | -------- | ----------------------------------------------------------- |
| name      | String   | Nom de la 'DB' utilisé                                      |
| callback  | Function | Fonction à lancer lorsque la création du stockage est finie |

### - find(query, callback)

Trouve un objet dans la 'DB'

| Arguments | Type     | Description                                    |
| --------- | -------- | ---------------------------------------------- |
| query     | Object   | La requête à comparer                          |
| callback  | Function | Fonction à lancer quand la recherche est finie |

### - findAll(callback)

Trouve tout les objets dans la 'DB'

| Arguments | Type     | Description                                    |
| --------- | -------- | ---------------------------------------------- |
| callback  | Function | Fonction à lancer quand la recherche est finie |

### - save(updateData, callback, id)

Sauvegarde l'_updateData_ dans la 'DB', si non existant crée un nouvel objet. Sinon met à jour l'objet

| Arguments  | Type     | Description                                     |
| ---------- | -------- | ----------------------------------------------- |
| updateData | Object   | Data à sauvegarder                              |
| callback   | Function | Fonction à lancer quand la sauvegarde est finie |
| id         | String   | Id de l'objet à modifier                        |

### - remove(id, callback)

Supprime l'objet ayant l'_id_ de la 'DB'

| Arguments | Type     | Description                                      |
| --------- | -------- | ------------------------------------------------ |
| id        | String   | Id de l'objet à supprimer                        |
| callback  | Function | Fonction à lancer quand la suppression est finie |

### - drop(callback)

Supprime la 'DB' entière

| Arguments | Type     | Description                                      |
| --------- | -------- | ------------------------------------------------ |
| callback  | Function | Fonction à lancer quand la suppression est finie |

## model.js

Fichier initiant le modèle servant à gérer la 'DB'

### - Model(storage)

Initie un nouveau modèle et lie la 'DB'

| Arguments | Type   | Description                       |
| --------- | ------ | --------------------------------- |
| storage   | Object | Référence au stockage coté client |

> - Arguments
>   - storage:
>     - Référence au stockage coté client
>     - type : Object

### - create(title, callback)

Crée un nouveau modèle todo

| Arguments | Type     | Description                                   |
| --------- | -------- | --------------------------------------------- |
| title     | String   | Titre du todo                                 |
| callback  | Function | Fonction à lancer quand la création est finie |

### - read(query, callback)

Cherche et retourne un modèle dans la 'DB'.

- Si le _query_ est une String : cherche par Id
- Si le _query_ est un Objet : compare pour trouver l'objet

| Arguments | Type            | Description                                    |
| --------- | --------------- | ---------------------------------------------- |
| query     | String / Object | Requête à trouver/comparer                     |
| callback  | Function        | Fonction à lancer quand la recherche est finie |

### - update(id, data, callback)

Met à jour le modèle ayant l'_id_ avec les _data_ données

| Arguments | Type     | Description                                      |
| --------- | -------- | ------------------------------------------------ |
| id        | String   | Id de l'objet à mettre à jour                    |
| data      | Object   | Données mis à jour                               |
| callback  | Function | Fonction à lancer quand la mise à jour est finie |

### - remove(id, callback)

Supprime le modèle ayant l'_id_ de la 'DB'

| Arguments | Type     | Description                                      |
| --------- | -------- | ------------------------------------------------ |
| id        | String   | Id de l'objet à supprimer                        |
| callback  | Function | Fonction à lancer quand la suppression est finie |

### - removeAll(callback)

Supprime tout de la 'DB'

| Arguments | Type     | Description                                      |
| --------- | -------- | ------------------------------------------------ |
| callback  | Function | Fonction à lancer quand la suppression est finie |

### - getCount(callback)

Retourne le nombre de todos

| Arguments | Type     | Description                                             |
| --------- | -------- | ------------------------------------------------------- |
| callback  | Function | Fonction à lancer lorsque l'on a reçu le nombre de todo |

## template.js

Fichier définissant le template utilisé lors de l'affichage

### - Template()

Définit le template d'affichage par défaut des todos

### - show(data)

Crée un élément HTML `<li>` et le retourne pour le placer dans l'application. Utilise les clés de _data_ pour remplacer les valeurs voulue dans le template de base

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

retourne la mise à jour du texte dans le bouton '_Clear completed_'

> - Arguments
>   - completedTodos:
>     - Nombre de todos actifs
>     - type : Number

## view.js

Fichier gérant l'affichage du DOM. Il y a 2 point d'entré [bind()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--bindevent-handler) et [render()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--renderviewcmd-parameter), qui, respectivement vont gérer les événements et le rendu de l'application

### - View(template)

Crée une instance de view et lie le template

> - Arguments
>   - template:
>     - Référence au template
>     - type : Object

### - render(viewCmd, parameter)

Point d'entré permettant le rendu de l'application

- _viewCmd_ :
  - 'showEntries' : appelle [template.show()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--showdata)
  - 'removeItem' : appelle [\_removeItem()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_removeitemid)
  - 'updateElementCount' : appelle [template.itemCounter()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--itemcounteractivetodos)
  - 'clearCompletedButton' : appelle [\_clearCompletedButton()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_clearcompletedbuttoncompletedcount-visible)
  - 'contentBlockVisibility' : affiche ou rend invisible le footer de la todo list
  - 'toggleAll' : complete tout les todos
  - 'setFilter' : appelle [\_setFilter()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_setfiltercurrentpage)
  - 'clearNewTodo' : enlève le texte dans l'input après l'ajout d'un todo
  - 'elementComplete' : appelle [\_elementComplete()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_elementcompleteid-completed)
  - 'editItem' : appelle [\_editItem()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_edititemid-title)
  - 'editItemDone' : appelle [\_editItemDone()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_edititemdoneid-title)

> - Arguments
>   - viewCmd:
>     - Fonction à appeler
>     - type : String
>   - parameter:
>     - Paramètre à passer à la fonction appelée
>     - type : Object | String

### - \_removeItem(id)

Supprime l'élément du DOM ayant l'_id_

> - Arguments
>   - id:
>     - Id de l'élément à supprimer
>     - type : String

### - \_clearCompletedButton(completedCount, visible)

Affiche ou cache le bouton '_Clear completed_'

> - Arguments
>   - completedCount:
>     - Nombre de todos complétés
>     - type : Number
>   - completedCount:
>     - Bouton visible ou pas
>     - type : Boolean

### - \_setFilter(currentPage)

Filtre les todos en fonction de la _currentPage_

> - Arguments
>   - currentPage:
>     - Hash de la page affichée
>     - type : String

### - \_elementComplete(id, completed)

Ajoute, ou supprime si présente, la classe _completed_ au todo ayant l'_id_

> - Arguments
>   - id:
>     - Id du todo ciblé
>     - type : String
>   - completed:
>     - Todo fini ou non
>     - type : Boolean

### - \_editItem(id, title)

Ajoute un input pour permettre la mise à jour du todo ayant l'_id_

> - Arguments
>   - id:
>     - Id du todo ciblé
>     - type : String
>   - title:
>     - Titre de base du todo avant modification
>     - type : String

### - \_editItemDone(id, title)

Supprime l'input de mise à jour du todo ayant l'_id_

> - Arguments
>   - id:
>     - Id du todo ciblé
>     - type : String
>   - title:
>     - Titre de base du todo après modification
>     - type : String

### - bind(event, handler)

Point d'entré permettant l’attachement d'écouteurs d'événement

- _event_
  - 'newTodo'
  - 'removeCompleted'
  - 'toggleAll'
  - 'itemEdit'
  - 'itemRemove'
  - 'itemToggle'
  - 'itemEditDone'
  - 'itemEditCancel'

> - Arguments
>   - event:
>     - Evénement sélectionné
>     - type : String
>   - handler:
>     - Fonction gérant l'événement
>     - type : Function

### - \_itemId(element)

Retourne l'id de l'_element_

> - Arguments
>   - element:
>     - Élément ciblé
>     - type : Element

### - \_bindItemEditDone(handler)

Définit l'_handler_ après l'édition d'un todo

> - Arguments
>   - handler:
>     - Fonction gérant la fin d'édition de todos
>     - type : Function

### - \_bindItemEditCancel(handler)

Définit l'_handler_ après l'annulation d'édition d'un todo

> - Arguments
>   - handler:
>     - Fonction gérant l'annulation d'édition de todos
>     - type : Function

## controller.js

Fichier faisant le lien entre le modèle et la view

### - Controller(model, view)

initialise le _controller_ actant comme contrôle entre _model_ et _view_

> - Arguments
>   - model:
>     - Référence au modèle
>     - type : Object
>   - view:
>     - Référence à la view
>     - type : Object

### - setView(locationHash)

charge et initialise la view

> - Arguments
>   - locationHash:
>     - Hash de la page
>     - type : String

### - showAll()

Cherche tout les todos et les affiches dans la todo list

### - showActive()

Cherche tout les todos actif et les affiches

### - showCompleted()

Cherche tout les todos complétés et les affiches

### - addItem(title)

Crée un todo et l'affiche

> - Arguments
>   - title:
>     - Titre du todo
>     - type : String

### - editItem(id)

Démarre l'édition du todo ayant l'_id_

> - Arguments
>   - id:
>     - Id du todo ciblé
>     - type : String

### - editItemSave(id, title)

Termine l’édition d'un todo ayant l'_id_ avec succès

> - Arguments
>   - id:
>     - Id du todo ciblé
>     - type : String
>   - title:
>     - Titre modifié du todo
>     - type : String

### - editItemCancel(id)

Annule l'édition du todo ayant l'_id_

> - Arguments
>   - id:
>     - Id du todo ciblé
>     - type : String

### - removeItem(id)

Supprime le todo ayant l'_id_ du DOM et de la 'DB'

> - Arguments
>   - id:
>     - Id du todo ciblé
>     - type : String

### - removeCompletedItems()

Supprime les todo complétés du DOM et de la 'DB'

### - toggleComplete(id, completed, silent)

Met à jour le statut de complétion (_completed_) du todo ayant l'_id_

> - Arguments
>   - id:
>     - Id du todo ciblé
>     - type : String
>   - completed:
>     - Todo complété ou non
>     - type : Boolean
>   - silent:
>     - Empêche le re-filtrage du todo
>     - type : Boolean | Undefined

### - toggleAll(completed)

Met à jour le statut de complétion (_completed_) de tout les todos

> - Arguments
>   - completed:
>     - Todo complété ou non
>     - type : Boolean

### - \_updateCount()

met à jour les éléments qui changent dépendant des todos restants

### - \_filter(force)

Filtre les todos en fonction de la route active (hash)

> - Arguments
>   - force:
>     - Force les todos a être re-affiché (lors d'un ajout de todo)
>     - type : Boolean | Undefined

### - \_updateFilterState(currentPage)

Met à jour la route active (clé _\_activeRoute_ de l'objet _controller_) par rapport à la _currentPage_ permettant le filtrage

> - Arguments
>   - currentPage:
>     - Hash de la page affichée
>     - type : String
