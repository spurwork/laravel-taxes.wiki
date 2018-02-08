| Configuration | Description |
| ------------- |:-------------:|
| `user ` | This configuration specifies the class name for `User` models. The Laravel default is `\Illuminate\Foundation\Auth\User::class` but another common setting would be `\App\Users\User::class` for Laravel projects that extend the base model. |
| `tables.* ` | These configuration settings specify the table names for the models used by the library. |
| `rates.* ` | Some taxes have a standard rate but also allow for rates to vary between entities based on age or past performance. The default configuration file provides the standard rates. |