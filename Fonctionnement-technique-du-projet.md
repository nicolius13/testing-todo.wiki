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

- [ view.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#viewjs)

  - [View](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--viewtemplate)
  - [render](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--renderviewcmd-parameter)
  - [\_removeItem](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_removeitemid)
  - [\_clearCompletedButton](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_clearcompletedbuttoncompletedcount-visible)
  - [\_setFilter](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_setfiltercurrentpage)
  - [\_elementComplete](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_elementcompleteid-completed)
  - [\_editItem](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_edititemid-title)
  - [\_editItemDone](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_edititemdoneid-title)
  - [bind](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--bindevent-handler)
  - [\_itemId](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_itemidelement)
  - [\_bindItemEditDone](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_binditemeditdonehandler)
  - [\_bindItemEditCancel](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_binditemeditcancelhandler)

- [ controller.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#controllerjs)
  - [Controller](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--controllermodel-view)
  - [setView](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--setviewlocationhash)
  - [showAll](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--showall)
  - [showActive](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--showactive)
  - [showCompleted](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--showcompleted)
  - [addItem](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--additemtitle)
  - [editItem](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--edititemid)
  - [editItemSave](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--edititemsaveid-title)
  - [editItemCancel](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--edititemcancelid)
  - [removeItem](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeitemid)
  - [removeCompletedItems](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removecompleteditems)
  - [toggleComplete](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--togglecompleteid-completed-silent)
  - [toggleAll](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--toggleallcompleted)
  - [\_updateCount](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_updatecount)
  - [\_updateCount](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_filterforce)
  - [\_filter](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_filterforce)
  - [\_updateFilterState](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--_updatefilterstatecurrentpage)

## helper.js

Fichier contenant des aides utilisées à travers toute l'application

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

Retourne tout les éléments sélectionnés par leurs sélecteurs CSS (_selector_)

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
>     - Type d’événement
>     - type : String
>   - callback:
>     - Fonction a appeler lors de l’événement
>     - type : Function
>   - useCapture:
>     - Indique si l'événement de ce type sera distribué au listener enregistré avant d'être envoyé à toute EventTarget
>     - type : Boolean

### - \$delegate(target, selector, type, handler)

Ajoute un écouteur d’événement de _type_ à toutes les _target_ qui lance _handler_.
Utilise _addEventListener_

> - Arguments
>   - target:
>     - Élément auquel l’événement est attaché
>     - type : Element
>   - selector:
>     - Sélecteur CSS de l'élément ciblé
>     - type : String
>   - type:
>     - Type d’événement
>     - type : String
>   - handler:
>     - Fonction a appeler lors de l’événement
>     - type : Function

### - \$parent(element, tagName)

Retourne le parent de l'_element_ avec le _tagName_ donné

> - Arguments
>   - element:
>     - Élément du quel on cherche le parent
>     - type : Element
>   - tagName:
>     - tag de l’élément recherché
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

Appel la fonction [controller.setView()](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--setviewlocationhash)

## store.js

Fichier gérant la sauvegarde des todos

### - Store(name, callback)

Crée un nouveau stockage si il n'y en a pas d'existant

> - Arguments
>   - name:
>     - Nom de la 'DB' utilisé
>     - type : String
>   - callback:
>     - Fonction à lancer lorsque la création du stockage est finie
>     - type : Function

### - find(query, callback)

Trouve un objet dans la 'DB'

> - Arguments
>   - query:
>     - La requête à comparer
>     - type : Object
>   - callback:
>     - Fonction à lancer quand la recherche est finie
>     - type : Function

### - findAll(callback)

Trouve tout les objets dans la 'DB'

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

Fichier initiant le modèle servant à gérer la 'DB'

### - Model(storage)

Initie un nouveau modèle et lie la 'DB'

> - Arguments
>   - storage:
>     - Référence au stockage coté client
>     - type : Object

### - create(title, callback)

Crée un nouveau modèle todo

> - Arguments
>   - title:
>     - Titre du todo
>     - type : String
>   - callback:
>     - Fonction à lancer quand la création est finie
>     - type : Function

### - read(query, callback)

Cherche et retourne un modèle dans la 'DB'.

- Si le _query_ est une String : cherche par Id
- Si le _query_ est un Objet : compare pour trouver l'objet

> - Arguments
>   - query:
>     - Requête à trouver/comparer
>     - type : String | Object
>   - callback:
>     - Fonction à lancer quand la recherche est finie
>     - type : Function

### - update(id, data, callback)

Met à jour le modèle ayant l'_id_ avec les _data_ données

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

Supprime le modèle ayant l'_id_ de la 'DB'

> - Arguments
>   - id:
>     - Id de l'objet à supprimer
>     - type : String
>   - callback:
>     - Fonction à lancer quand la suppression est finie
>     - type : Function

### - removeAll(callback)

Supprime tout de la 'DB'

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
