
Attributes
----------

### Identity
* **`iri`** (*type*: string): internationalized resource identifier of the board.
* **`parent`** (*type*: string): parent internationalized resource identifier of the board.
  * *note*: used for the community nesting feature of boards.

### Display
* **`title`** (*type*: string, *null*): optional display title of the board.
* **`subtitle`** (*type*: string, *null*): optional display subtitle of the board.

### Ownership
* **`founderID`** (*type*: number for SQL else UUID, *null*): optional reference to the founder of the board.
* **`type`** (*type*: number): 

### Configuration
#### Personalization
* **`anonymousName`** (*type*: string, *max*: 255, *null*): name to use for anonymous posts.
  * *note*: when null, the global value is used instead.

#### Access Control
* **`permitInternet`** (*type*: boolean, *default*: true): defines whether the board permits access from the common Internet.
* **`permitTor`** (*type*: boolean, *default*: true): defines whether the board permits access from the Tor network.
* **`permitUser`** (*type*: boolean, *default*: true): defines whether the board permits access with User accounts.
* **`permitTripCode`**

### Temporal Lookup
* **`created`** (*type*: date, *default*: now): the creation timestamp.
* **`updated`** (*type*: date, *default*: now): the update timestamp.
* **`deleted`** (*type*: date, *null*): the deletion timestamp.