To validate the request data, you need to use the ValidationTrait, and implement the abstract methods validationRules and validationMessages, like bellow:

``` php

use JulianoBailao\LaravelEasyApi\QueryTrait;
use JulianoBailao\LaravelEasyApi\SaveTrait;
use JulianoBailao\LaravelEasyApi\StoreTrait;
use JulianoBailao\LaravelEasyApi\UpdateTrait;
use JulianoBailao\LaravelEasyApi\ValidationTrait;

class DonkeyController extends Controller
{
  use QueryTrait, SaveTrait, StoreTrait, UpdateTrait, ValidationTrait;

  proteced function validationRules($method, $id = null)
  {
    // you can build validation rules diferents from store and update methods
    // to do this, make a condition in the $methos param, this will be
    // 'store' or 'update' according to the method.
    if ($method == 'update') {
      return [
        'foo' => 'required',
        'bar' => 'required|numeric',
      ];
    }

    return [
      'foo' => 'required|numeric',
    ];
  }

  protected function validationMessages($method, $id = null)
  {
    // the same can be made with the validation messages.
    if ($method = 'update') {
      return [
        'foo.required' => 'Hey! This is a update, please tell me what is the foo value!'
      ];
    }

    return [
      'foo.numeric' => 'Hey! Foo need be a number!'
    ];
  }
}
```