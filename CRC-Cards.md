# Inventory
## InventoryActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays a list of household items from the ItemList | InventorySearchActivity |
| Displays the total value of all displayed items. | InventoryViewController |
| Allows searching items on description using keywords | InventoryListAdapter |
| Allows searching, filtering and sorting of the items. | Item |
| Displays a button for adding a new item. | NavigationController |
| Allows the user to multi-select the items and perform operations on them: deleting the items and editings tags. | BlackBoxDB |
| Allows the user to edit each item by clicking on one. | ConfirmDeleteActivity |
| Allows the user to log out and view profile by clicking on the profile picture. |  |

## InventoryListAdapter
| Responsibilities | Collaborators |
| --- | --- |
| Extends ArrayAdapter class. | Item |
| Gets all the views needed to display an item's information. | BlackBoxDB |
| Updates InventoryList when an addition or deletion of an item is made | InventoryActivity |

## InventoryAddEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows users to input information of a new item or edit an existing item. | BlackBoxDB |
| Validates input values. | Item |
| Communicates changes made to items to the BlackBoxDB. | NavigationController |
| Displays the selected item's informations on the input fields if the user is editing an existing item. | ConfirmDeleteActivity |
| Notifies the Item class to update its values when changes are made. |  |

## InventoryViewController
| Responsibilities | Collaborators |
| --- | --- |
| Defines a dialog pop-up interface that can be implemented by other activities. | Item |
| Sorts the items in the InventoryList based on various criteria | BlackBoxDB |
| Sends the sorted or unsorted InventoryList to the InventoryActivity for display. | InventoryActivity |
| Allows user to search for items through any category | InventorySearchActivity |
|  | InventoryListAdapter |

## InventorySearchActivity
| Responsibilities | Collaborators |
| --- | --- |
| Gets user input and call a query to database to retrieve list of items with matching keywords in the description | BlackBoxDB |
| Update the view on the app to display the new list of items | InventoryViewController |
|  |  |
