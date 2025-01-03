To enable selection of rows you just have to activate some settings. Like this:

```
    settings = MhItemsViewSettings<DemoItem>();
    settings.selectionSettings.selectionMode = MhItemsViewSelectionModes.multiple;
    settings.selectionSettings.selectionType = MhItemsViewSelectionTypes.fullRow;
    settings.selectionSettings.showSelectColumn = true;

```

Where MhItemsViewSelectionModes brings three options:

```
enum MhItemsViewSelectionModes { none, single, multiple }
```

And MhItemsViewSelectionTypes brings two options:

```
enum MhItemsViewSelectionTypes { fullRow, selectionColumnOnly }
```

Of course you need to set showSelectColumn to true, if you want to use MhItemsViewSelectionTypes.selectionColumnOnly!