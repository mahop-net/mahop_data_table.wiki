Be aware: In dart some situations are NOT detected during compile time but throw a '...' is not a subtype of type '...' ("type mismatch error") during runtime. This also happens in MhItemsView if you forget or mix types of generics. Background infos you can find here:
- https://github.com/dart-lang/language/issues/524
- https://github.com/dart-lang/language/issues/3385

So if you get an error like this during runtime you have to check your generic definitions.
![image](https://github.com/user-attachments/assets/a6283d2b-a49d-4a25-8044-ea0430c4d4f9)

Most of the time the error comes, if you forget to define the generic type in this situations:

***

WRONG
```
List<MhItemsViewColumnDef> columnDefs = [];
```

CORRECT
```
List<MhItemsViewColumnDef<ExampleItem>> columnDefs = [];
```

***


WRONG
```
columnDefs.add(MhItemsViewColumnDef(....));
```

CORRECT
```
columnDefs.add(MhItemsViewColumnDef<ExampleItem>(...));
```

***


WRONG
```
MhItemsViewSettings<ExampleItem> settings = MhItemsViewSettings(...);
```

CORRECT
```
MhItemsViewSettings<ExampleItem> settings = MhItemsViewSettings<ExampleItem>(...);
```

***


And so on...
