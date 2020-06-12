1. ### [Fonctionnement du projet](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-du-projet)

2. ### [Fonctionnement technique du projet](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet)

- #### [ helper.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#helperjs)

  - [qs](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--qsselector-scope)
  - [qsa](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--qsaselector-scope)
  - [\$on](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--ontarget-type-callback-usecapture)
  - [\$delegate](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--delegatetarget-selector-type-handler)
  - [\$parent](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--parentelement-tagname)

- #### [app.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#appjs)

  - [Todo](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--todoname)
  - [setView](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#setview)

- #### [ store.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#storejs)

  - [Store](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--storename-callback)
  - [find](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--findquery-callback)
  - [findAll](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--findallcallback)
  - [save](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--saveupdatedata-callback-id)
  - [remove](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeid-callback)
  - [drop](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeid-callback)

- #### [ model.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#modeljs)

  - [Model](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--modelstorage)
  - [create](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--createtitle-callback)
  - [read](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--readquery-callback)
  - [update](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--updateid-data-callback)
  - [remove](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeid-callback-1)
  - [removeAll](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--removeallcallback)
  - [getCount](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--getcountcallback)

- #### [ template.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#templatejs)

  - [Template](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--template)
  - [show](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--showdata)
  - [itemCounter](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--itemcounteractivetodos)
  - [clearCompletedButton](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#--clearcompletedbuttoncompletedtodos)

- #### [ view.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#viewjs)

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

- #### [ controller.js](https://github.com/nicolius13/testing-todo/wiki/Fonctionnement-technique-du-projet#controllerjs)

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
