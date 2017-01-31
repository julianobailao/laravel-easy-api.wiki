## Customize this!
If, in some case, yo need to customize the response data, or implements the query of same method, you can use the transformers.

![Transformers](https://media.giphy.com/media/s5C4U3oAw4yeQ/giphy.gif)

### Index tranformers

``` php
use JulianoBailao\LaravelEasyApi\QueryTrait;
use JulianoBailao\LaravelEasyApi\IndexTrait;

class MyController extends Controller
{
  use QueryTrait, IndexTrait;

  protected function transformIndexQuery($query, Request $request)
  {
     // If you want to get the original query:
     $query = $this->indexQuery($query);

     // If tou want same data from the request:
     $query = $query->where('foo', '=', $request->get('bar'));

     return $query->with('Monkeys')->orderBy('foo');
  }

  // To modify the response data, you need to implement this method:
  protected function transformIndexResponse(array $data)
  {
    // if you want the original data:
    $data = $this->indexResponse($data);
    $data['foo'] = 'bar';
    
    return $data;
  }
}
```

### Show tranformers

``` php
use JulianoBailao\LaravelEasyApi\QueryTrait;
use JulianoBailao\LaravelEasyApi\ShowTrait;

class MyController extends Controller
{
  use QueryTrait, ShowTrait;

  protected function transformShowQuery($query, Request $request)
  {
     // If you want to get the original query:
     $query = $this->indexQuery($query);

     // If tou want same data from the request:
     $query = $query->where('foo', '=', $request->get('bar'));

     return $query->with('Monkeys')->orderBy('foo');
  }

  // To modify the response data, you need to implement this method:
  protected function transformShowResponse(array $data, $id)
  {
    // if you want the original data:
    $data = $this->showResponse($data, $id);
    $data['foo'] = 'bar';
  
    return $data;
  }
}
```

### Store tranformers

``` php
use JulianoBailao\LaravelEasyApi\QueryTrait;
use JulianoBailao\LaravelEasyApi\SaveTrait;
use JulianoBailao\LaravelEasyApi\StoreTrait;

class MyController extends Controller
{
  use QueryTrait, SaveTrait, StoreTrait;

  protected function transformStoreQuery($query, Request $request)
  {
     // If you want to get the original query:
     $query = $this->saveQuery($query, $request);

     // or implement your own data:
     $register = new $query();
     $register->foo = 'bar';
     $register->bar = 'foo';
     $register->save();

     return $register;
  }

  // To modify the response data, you need to implement this method:
  protected function transformStoreResponse(array $data, $method)
  {
    // if you want the original data:
    $data = $this->saveResponse($data, $method);
    $data['foo'] = 'bar';
  
    return $data;
  }
}
```

### Update tranformers

``` php
use JulianoBailao\LaravelEasyApi\QueryTrait;
use JulianoBailao\LaravelEasyApi\SaveTrait;
use JulianoBailao\LaravelEasyApi\UpdateTrait;

class MyController extends Controller
{
  use QueryTrait, SaveTrait, UpdateTrait;

  protected function transformUpateQuery($query, Request $request, $id)
  {
     // If you want to get the original query:
     $query = $this->saveQuery($query, $request, $id);

     // or implement your own data:
     $register = $query->findOrFail($id);
     $register->foo = 'bar';
     $register->bar = 'foo';
     $register->save();

     return $query->findOrFail($register->id);
  }

  // To modify the response data, you need to implement this method:
  protected function transformUpdateResponse(array $data, $method, $id)
  {
    // if you want the original data:
    $data = $this->saveResponse($data, $method, $id);
    $data['foo'] = 'bar';
  
    return $data;
  }
}
```