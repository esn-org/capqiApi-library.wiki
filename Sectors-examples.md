* [get()](#get)

***

## [get()](Sectors#get)

#### Example 1:

```php
  $list = $sectors->get();
  print_r($list);
```
#### Response
Array (
  [type] => response 
  [total] => 152 
  [data] => Array ( 
    [0] => Array ( 
      [id]   => 1 
      [name] => Accounting) 
    [1]   => Array ( ... ) 
    [...] => Array ( ... ) 
    [151] => Array ( 
      [id]   => 152 
      [name] => Charities 
    ) 
  ) 
)

```

```