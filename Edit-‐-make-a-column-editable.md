## Build in inline edit functionality

To make a column editable you have to provide a callback for getEditValue and setEditValue in the column def like this.

```
columnDefs.add(MhItemsViewColumnDef<DemoItem>(id: "text", 
   header: "Text", columnWidth: 250, getDisplayValue: (item) => item.text, 
   getEditValue: (item) => item.text, 
   setEditValue: (item, value) => item.text = value?.toString() ?? ""));
```

