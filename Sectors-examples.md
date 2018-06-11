* [get()](#get)

***

## [get()](Sectors#get)

#### Example 1: retrieve a list with all sectors.

```php
  $list = $sectors->get();
  print_r($list);
```
###### Response

```
Array (
  [type] => response 
  [total] => 152 
  [data] => Array ( 
    [0] => Array ( 
      [id]   => 1 
      [name] => Accounting
    )
    [1]   => Array ( ... ) 
    ... 
    [151] => Array ( 
      [id]   => 152 
      [name] => Charities 
    ) 
  ) 
)
```