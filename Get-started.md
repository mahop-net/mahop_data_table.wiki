First of all you need a Model or ViewModel. e.g.:
```
class ExampleItem {
  String text;
  int index;

  ExampleItem({required this.text, required this.index});

  // This override is needed for better display of item name in drag drop feedback (otherwise "instance of ..." is displayed)
  @override
  String toString() {
    return "Example item $index";
  }
}
```
You don't need to override the toString() function, but if you want to use drag and drop and/or reorder MhItemsView uses the toString() function to generate the ToolTipText.


And then you need some columns. 

```
List<MhItemsViewColumnDef<ExampleItem>> columnDefs = [];
columnDefs.add(MhItemsViewColumnDef<ExampleItem>(id: "index", header: "Index", columnWidth: 50, getDisplayValue: (item) => item.index));
columnDefs.add(MhItemsViewColumnDef<ExampleItem>(id: "text", header: "Text", columnWidth: 250, getDisplayValue: (item) => item.text));
```

Optionally you can add some settings.

```
MhItemsViewSettings<ExampleItem> settings = MhItemsViewSettings<ExampleItem>(
   rowHeight: 25,
   headerHeight: 30,
   displayHeader: true,
   selectionSettings: MhItemsViewSelectionSettings(
     showSelectColumn: true,
     selectionMode: MhItemsViewSelectionModes.multiple,
   ),
);
```


Now you can display your DataTable. e.g.:

```
List<ExampleItem> items = getItems();
return Scaffold(
   appBar: AppBar(
     title: Text(widget.title),
   ),
   body: MhItemsView<ExampleItem>(itemsSource: items, columnDefs: columnDefs, settings: settings),
);
```

That's it for your first little DataTable.
