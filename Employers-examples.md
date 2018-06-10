* [get()](#get)
* [getList()](#getlist)
* [getListPage()](#getlistpage)
* [put()](#put)
* [search()](#search)

***

## [get()](Employers#get)

#### Example 1:

```php
  $list = $employers->get('internsgopro_be');
  print_r($list);
```
###### Response


```
Array ( 
  [type] => response
  [total] => 1 
  [data] => Array ( 
    [0] => Array ( 
      [tw_id] => internsgopro_be 
      [employer_name] => InternsGoPro 
      [country_code] => BE 
      [country_name] => Belgium 
      [average_ratings] => 4.2 
      [avg_learning_experience] => 4 
      [avg_supervision_guidance] => 4 
      [avg_work_environment] => 4 
      [avg_career_development] => 4 
      [avg_offer_and_contract] => 5 
      [avg_compensation_benefits] => 4 
      [number_of_employee_range] => n-a 
      [recommended_employer_percentage] => 100 
      [average_payment_amount] => 0 
      [sector_name] => Internet 
      [total_reviews] => 1 
      [profile_url] => https://www.transparencyatwork.org//employers/internsgopro_be 
      [employer_label] => 
      [employer_label_url] => 
    ) 
  ) 
) 
```

#### Example 2:

```php
  $list = $employers->get('');
  print_r($list);
```
###### Response

```
Array ( 
  [type]  => response 
  [total] => 0 
  [data]  => Array ( ) 
) 
```

#### Example 3:

```php
  $list = $employers->get('foo');
  print_r($list);
```
###### Response

```
Array (
  [type] => error
  [message] => can't find record with friendly id: "foo"
)
```


***

## [getList()](Employers#getlist)

#### Example 1:

```php
  $list = $employers->getList();
  print_r($list);
```

###### Response

```
Array ( 
  [type]  => response 
  [total] => 387 
  [data]  => Array ( 
    [0] => Array ( 
      [tw_id] => internsgopro_be 
      [employer_name]   => InternsGoPro 
      [country_code]    => BE 
      [country_name]    => Belgium 
      [average_ratings] => 4.2 
    ) 
    [1] => Array ( ... )
    ...
    [386] => Array ( ... )
  )
)
```

***

## [getListPage()](Employers#getListPage)
#### Example 1:

```php
  $list = $employers->getListPage(0));
  print_r($list);
```
###### Response
```
Array ( 
  [type] => error 
  [message] => Page cannot be lower than 1.
)
```

#### Example 2:

```php
  $list = $employers->getListPage());
  print_r($list);
```
###### Response
```
Array ( 
  [type] => response [total] => 15 
  [data] => Array ( 
    [0] => Array ( 
      [tw_id] => internsgopro_be 
      [employer_name] => InternsGoPro 
      [country_code] => BE 
      [country_name] => Belgium [average_ratings] => 4.2 
    )
    [1] => Array ( )
    ...
    [14] => Array ( ) 
  )
  [page_info] => Array ( 
    [page] => 1 
    [total_pages] => 26 
    [total_records] => 387 
    [records_per_page] => 25
  ) 
) 
```

#### Example 3:

```php
  $list = $employers->getListPage(2));
  print_r($list);
```
###### Response

```
Array ( 
  [type] => response [total] => 15 
  [data] => Array ( 
    [0] => Array ( 
      [tw_id] => internsgopro_be 
      [employer_name] => InternsGoPro 
      [country_code] => BE 
      [country_name] => Belgium [average_ratings] => 4.2 
    )
    [1] => Array ( )
    ...
    [14] => Array ( ) 
  )
  [page_info] => Array ( 
    [page] => 2 
    [total_pages] => 26 
    [total_records] => 387 
    [records_per_page] => 25
  )
) 

```

#### Example 4:

```php
  $list = $employers->getListPage(999));
  print_r($list);
```
###### Response

```
Array ( 
  [type] => error 
  [message] => Page requested doesn't exist. 
) 
```


***

## [put()](Employers#put)

***

## [search()](Employers#search)

#### Example 1:

```php
  $search = ['employer_name' => 'InternsGoPro'];
  $list = $employers->search($search);
  print_r($list);
```
###### Response

```
Array ( 
  [type] => response 
  [total] => 1 
  [data] => Array (
    [0] => Array (
      [tw_id] => internsgopro_be 
      [employer_name] => InternsGoPro 
      [country_code] => BE 
      [country_name] => Belgium 
      [average_ratings] => 4.2
    )
  )
) 
```