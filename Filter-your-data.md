## Simple way

MhItemsView provides a function called setFilter. Here you can provide a callback function which ist called for each item and should return true, if the item should be displayed and false if the item should NOT be displayed.

Here is the filter code used in the demo app. A TextField placed above the MhItemsView.

```
                child: TextField(
                  decoration: const InputDecoration(isDense: true, contentPadding: EdgeInsets.all(8)),
                  onChanged: (filterValue) {
                    mhItemsView.setFilter((item) {
                      filterValue = filterValue.toLowerCase();
                      var filterTokens = filterValue.split(" ");
                      for (var filterToken in filterTokens) {
                        var found = false;
                        if (item.firstName.toLowerCase().contains(filterToken)) {
                          found = true;
                        }
                        if (item.lastName.toLowerCase().contains(filterToken)) {
                          found = true;
                        }
                        if (item.street.toLowerCase().contains(filterToken)) {
                          found = true;
                        }
                        if (item.city.toLowerCase().contains(filterToken)) {
                          found = true;
                        }
                        if (!found) {
                          return false;
                        }
                      }
                      return true;
                    });
                  },
                ),

```

Here the value entered by the user is split by spaces. And if all 'words' are found in some selected properties of the item the item is displayed. (In this way the user can search for example for the first an last name with the search value 'Max Sampleman' even if the first and last name are stored in different properties.)

## Complex way

You can use the following functions to create a complex filter:

- addFilter(bool Function(T item) displayItem)
- addFilterDef(MhItemsViewFilterDef<T> filterDef)
- refreshFilter()
- clearFilter()

With addFilter oder addFilterDef you can add multiple callbacks. I all callbacks return true for an item, it is displayed.