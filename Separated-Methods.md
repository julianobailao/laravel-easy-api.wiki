All method are based on Laravel resource controller, and separated in traits. See bellow about the base traits and the methods traits.

## Base Traits
This traits are needed to other traits run.

### QueryTrait
Needed for all other, this trait keep the model info, and some helper methods.

### SaveTrait
To avoid code repetition, this trait implements the save method, the traits of methods store and update, use this trait to save the data on database.

### ValidationTrait
Use this trait if you want to validate the request before save to the database.

## Method Traits
* [IndexTrait](#)
* [ShowTrait](#)
* [StoreTrait](#)
* [UpdateTrait](#)
* [DestroyTrait](#)