## One for all

You can use the ResourceTrait, this uses all traits of the package. In resume this:

``` php
use JulianoBailao\LaravelEasyApi\ResourceTrait;

class MyController extends Controller
{
  use ResourceTrait;
}
```

Is the same of this:

``` php
use JulianoBailao\LaravelEasyApi\QueryTrait;
use JulianoBailao\LaravelEasyApi\IndexTrait;
use JulianoBailao\LaravelEasyApi\ShowTrait;
use JulianoBailao\LaravelEasyApi\SaveTrait;
use JulianoBailao\LaravelEasyApi\ValidationTrait;
use JulianoBailao\LaravelEasyApi\StoreTrait;
use JulianoBailao\LaravelEasyApi\UpdateTrait;
use JulianoBailao\LaravelEasyApi\DestroyTrait;

class MyController extends Controller
{
  use QueryTrait, IndexTrait, ShowTrait, SaveTrait, ValidationTrait, StoreTrait, UpdateTrait, DestroyTrait;
}
```

## Expecific Methods
Case you need implement only expecific methods, you can use only the traits of this methos, but remenber, the QueryTrait is always required, and the SaveTrait is required from StoreTrait and UpdateTrait. See the example:

### Index and Show methods only

``` php
use JulianoBailao\LaravelEasyApi\QueryTrait;
use JulianoBailao\LaravelEasyApi\IndexTrait;
use JulianoBailao\LaravelEasyApi\ShowTrait;

class MyController extends Controller
{
  use QueryTrait, IndexTrait, ShowTrait;
}
```

### Only Store method without validation

``` php
use JulianoBailao\LaravelEasyApi\QueryTrait;
use JulianoBailao\LaravelEasyApi\SaveTrait;
use JulianoBailao\LaravelEasyApi\StoreTrait;

class MyController extends Controller
{
  use QueryTrait, SaveTrait, StoreTrait;
}
```
