### Create a Model:
Create a model and configure it has you wish.

``` php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Donkey extends Model
{
  //
}
```

### Create a controller
Create a controller, and use the ResourceTrait of this package. Exists one trait for each method from resource controller equivalent, if you want use a especific methods, and not all of then, read about [Independent Methods](#).

``` php

namespace App\Http\Controllers;

use JulianoBailao\LaravelEasyApi\ResourceTrait;

class DonkeyController extends Controller
{
  use ResourceTrait;
}
```

### Route
Configure your route like a resource controller:

``` php
Route::resource('donkeys', 'DonkeyController', ['except' => ['create', 'edit']]);
```

### It's runing!
You have a resource controller with the index, show, store, update and destroy methods, runing for model Donkey, in the /donkeys route.