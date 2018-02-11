Pixelbox is a Pythonic framework that transforms JSON markup into a Tkinter GUI:

![JSON markup to Tkinter GUI][json_to_gui]

## Presenters
PyLE Driver uses presenters, or contexts, to bind data and commands to graphic elements.
A presenter provides a context for a view. The context is automatically set on the root/master view when a `context` reference is found in the resources section:

```json
"resources": {
  "context": "test_app.presenters.sample_2.Sample_2"
}
```

One of the ways a context is useful is in binding commands to menus. In *Sample_2*, a menu is created with the following markup:
```json
  ["File", [
    "Item1", {"command": ""},
    "Item2", {"command": ""},
    "|", {},
    "Exit", {"parameter": "{view master}", "command": "{binding quit}"}
  ]]
```

Two items are created and will have no effect when clicked. A separator is added by using `|` as the label. The `Exit` menu provides both a command and a parameter for the command. *If a command is specified and no parameter is given then `None` is passed as the parameter value.* The markup interpreter has reference to two objects: the view and the binding context (or presenter). In this case, the parameter is going to pass the `master` attribute of the view object into the `quit` attribute of the presenter.

## Labels
```json
"header": {
  
  "l:presenters": "mod-test_app.presenters"
}
```

In the header, a *label* is created by the `l:` prefix. The label, in this case, references the module (`mod-` prefix), `test_app.presenters`.

[json_to_gui]: https://github.com/badkraft/razorware.pixelbox/blob/master/repo_images/json_to_gui.png "JSON markup to Tkinter GUI"