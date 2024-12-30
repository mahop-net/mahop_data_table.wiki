To add a column displaying a custom widget you can just use the buildDisplay() callback of the MhItemsViewColumnDef class. e.g.:

```
columnDefs.add(MhItemsViewColumnDef<ExampleItem>(
     id: "pos",
     header: "Pos",
     columnWidth: 50,
     buildDisplay: (context, item, displayInfo) => Container(
         color: displayInfo.rowIsSelected
             ? Colors.red
             : item.index % 2 == 0
                 ? Colors.yellow
                 : Colors.lightGreen,
         child: Center(child: Text(item.index.toString())))));
```

You get the buildContext, the model or viewModel of the row, and displayInfo [MhItemsViewDisplayInfo] which is holding some infos like height, width and some more infos about the current position and state of the row and cell.

Here you are completely free to display your custom widget. 

### **Keep in mind, that your function should work really quick because it is called very often if the users scrolls through your data.**