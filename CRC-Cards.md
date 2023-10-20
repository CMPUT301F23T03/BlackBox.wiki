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

## Item
| Responsibilities | Collaborators |
| --- | --- |
| Keeps a string of the name of the item. | BlackBoxDB |
| Keeps an array of tags. | InventoryListAdapter |
| Keeps an Date object of the date of purchase. | InventoryActivity |
| Keeps a double value of the value of the item. | InventoryAddEditActivity |
| Keeps a string of the make of the item. |  |
| Keeps a string of the model of the item. |  |
| Keeps a string of the serial number of the item. |  |
| Keeps a string of the brief description of the item. |  |
| Keeps a reference to an image |  |


# Database
## BlackBoxDB
| Responsibilities | Collaborators |
| --- | --- |
| Create a new item/tag with all of its information in the database. | BlackBoxDBConnector |
| Read the values of an item/tag in the database | Item |
| Update the values of an item/tag in the database | Tag |
| Delete an item/tag in the database | Most Activities |
| Set and retreive data relating to a user's profile |  |

## BlackBoxDBConnector
| Responsibilities | Collaborators |
| Connects to the Firebase Firestore database | BlackBoxDB |

# Tags
## Tag
| Responsibilities | Collaborators |
| --- | --- |
| Keeps a string of the name of the tag. | BlackBoxDB |
| Keeps an array of tags. | TagActivity |
| Keeps an Date object of the date of purchase. | Item |
| Keeps a double value of the value of the item. | AddEditItemActivity |
| Keeps a string of the make of the item. | InventoryListAdapter |
| Keeps a string of the model of the item. |  |
| Keeps a string of the serial number of the item. |  |
| Keeps a string of the brief description of the item. |  |
| Keeps a reference to an image |  |

## TagActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows the user to view a list of their existing tags | Tags |
| Allows the user to tap a tag from the list to open a new activity to edit it | BlackBoxDB |
| Allows the user to tap an add button to open a new activity to add a tag | NavigationController |

## TagListAdapter
| Responsibilities | Collaborators |
| --- | --- |
| Extends ArrayAdapter class. | Tag |
| Gets all the views needed to display an tag's information. | TagActivity |
| Updates inventory list when an addition or deletion of an tag is made |  |

## TagAddEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows users to input information of a new tag or edit an existing tag. | BlackboxDB |
| Validates input values. | Tag |
| Communicates changes made to tags in the TagActivity and to the TagDB. | TagActivity |
| Displays the selected tag's informations on the input fields if the user is editing an existing tag. | NavigationController |
| Notifies the tag class to update its values when changes are made. |  |

# User Profile and Settings
## ProfileActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows the user to see their profile | NavigationController |
| Information such as a profile picture, name, and bio should be displayed and editable | BlackBoxDB |

## SettingsActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows the user to change their username and password | ConfirmDeleteActivity |
| Allows the user to access the TagActvity | NavigationController |
| Allows the user to enable darkmode |  |
| Displays app credits |  |
| Allows the user to reset their inventory |  |

## LoginActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows the user to enter their username and password | Authenticator |
| Authenticates whether a user may access an account | NavigationController |
| Transfers the user to the main app after authenticating them |  |

## SignUpActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows the user to create an account | NavigationController |
| Makes the user to set a unique username | Authenticator |
| Makes the user choose a "strong" password |  |

# Other
## NavigationController
| Responsibilities | Collaborators |
| --- | --- |
| Controls the currently displayed activity | InventoryActivity |
| Handles the user changing activities by tapping buttons at bottom of the screen | InventoryAddEditActivity |
| Handles going back to previous activites when the user swipes "back" on their device | ExpenseActivity |
|  | ScanActivity |
|  | SettingsActivity |
|  | TagActivity |
|  | TagAddEditActivity |
|  | LoginActivity |
|  | SignUpActivity |
|  | ProfileActivity |

## ConfirmDeleteActivity
| Responsibilities | Collaborators |
| --- | --- |
| Defines a "deletion" interface that can be implemented by other activities. | InventoryActivity |
| Displays a confirmation pop-up with overwritable text | InventoryAddEditActivity |
| Has two buttons by default, one to cancel and one to confirm deletion. | TagAddEditActivity |
|  | Settings Activity |

## ExpenseActivity
| Responsibilities | Collaborators |
| --- | --- |
| Shows a list of tags. | Tag |
| Shows a diagram of all tags and the number of item that possesses it for each tag. | BlackBoxDB |
| Displays the total value of all items. | NavigationController |

## ScanActivity
| Responsibilities | Collaborators |
| --- | --- |
| Button to Camera | InventoryAddEditActivity |
| Button to Gallery | Inventory DB |
| Get the picture and retrieve Serial Number | DialogFragment |
| Validate Serial Number | View |
| pop-up fragment when Serial Number is invalid | NavigationController |
| Navigate the screen to a new InventoryAddEditActivity when Serial Number is valid | InventoryAddEditActivity |








