## Build in inline edit functionality

To make a column editable you have to provide a callback for getEditValue and setEditValue in the column def like this.

```
columnDefs.add(MhItemsViewColumnDef<DemoItem>(id: "text", 
   header: "Text", columnWidth: 250, getDisplayValue: (item) => item.text, 
   getEditValue: (item) => item.text, 
   setEditValue: (item, value) => item.text = value?.toString() ?? ""));
```

If you provide a getEditValue and setEditValue callback, MhItemsView is displaying an editor for the cell as soon as the user clicks or tabs the cell of this column.

The user can jump to the next row below with the enter key (up with shift enter) and to the right with the tab key (shift tab to the left).

## Custom editor

To use a custom editor just return your own widget on the buildDisplay callback.

```
columnDefs.add(MhItemsViewColumnDef<InvitationStatusItemViewModel>(
      id: "status",
      header: "Invitation status",
      columnWidth: 180,
      buildDisplay: (BuildContext context, InvitationStatusItemViewModel item, MhItemsViewDisplayInfo displayInfo) => buildInvitationStatus(context, item, displayInfo),
      allowSorting: true,
      getSortValue: (item) => item.invitationsStatus,
    ));

```

Here you can return any custom widget. In this sample the buildInvitationStatus function is called witch is building the custom widget.
