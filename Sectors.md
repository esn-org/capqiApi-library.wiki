The `Sectors` class will allow the developer to get or manipulate the sectors available in the API assigned to every employer.

We can declare this class by executing the following PHP code
```php
$api     = new CapqiApi();
$sectors = $api->newCollection('sectors', $auth);
```

As we can see, we need as second parameter the `$auth` object that is returned after executing the Auth functions.
If there is no errors, after executing the previous code, we will have the object `$sectors` and access to the following functions:

* [get()](#get)


Next, we will explain in detail each of the functions, the parameters accepted and the data returned when executed.


***


## get()


> This function returns a list of all the available sectors


|Parameter(s)|Description|
|---|---|
|No parameters needed|

Execution:
```php
$sectors->get();
```

Returned data


