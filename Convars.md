## lemon_xp_storage

* Type: string
* Default: (empty)
* Values: oxmysql/json

Sets the storage for the user data. By default, it tries to auto detect the best system to use (oxmysql if is running, a JSON file otherwise).

> [!CAUTION]
> Using JSON has serious performance and data loss penalties. It should only be used when you are running a small server with friends or you are doing tests. You have been warned.
