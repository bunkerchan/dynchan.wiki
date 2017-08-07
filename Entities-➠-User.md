
Attributes
----------

* **`username`** (*type*: string, *max*: 255, *required*, *unique*, *primary*): unique username of the end user.
* **`password`** (*type*: byte array, *max*: 60, *required*): bcrypt securely hashed password of the end user.
  * *internal only*
* **`name`** (*type*: string, *max*: 255, *null*): optional name value for global posts.
* **`email`** (*type*: string, *max*: 255 see [Errata 1690][rfc-errata-1690], *null*): optional e-mail value for global posts.
* **`defaultInsertName`**: (*type*: boolean, *default*: false): defines whether the `name` attribute should be automatically applied to global posts if it is non-null.
* **`defaultInsertEmail`**: (*type*: boolean, *default*: false): defines whether the `email` attribute should be automatically applied to global posts if it is non-null.

[rfc-errata-1690]: https://www.rfc-editor.org/errata_search.php?eid=1690