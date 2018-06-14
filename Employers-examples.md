* [get()](#get)
* [getList()](#getlist)
* [getListPage()](#getlistpage)
* [put()](#put)
* [search()](#search)

***

## [get()](Employers#get)

#### Example 1: retrieve data from a given employer by its ID.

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

#### Example 2: attempt to call the get method with an empty argument.

```php
  $list = $employers->get('');
  print_r($list);
```
###### Response
Note that it does not results in an error, but an empty data array.
```
Array ( 
  [type]  => response 
  [total] => 0 
  [data]  => Array ( ) 
) 
```

#### Example 3: attempt to call the get method with a non-existent employer ID.


```php
  $list = $employers->get('foo');
  print_r($list);
```
###### Response
Note that this does result into an error.

```
Array (
  [type] => error
  [message] => can't find record with friendly id: "foo"
)
```


***

## [getList()](Employers#getlist)

#### Example 1: retrieve the data from all employers.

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


#### Example 1: retrieve data from all the employers in a existing page.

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


#### Example 2: call to getListPage() with no page specified.

```php
  $list = $employers->getListPage());
  print_r($list);
```
###### Response
Response defaults to the first page.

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


#### Example 3: attempt to retrieve employers data from invalid page index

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

#### Example 4: attempt to retrieve employers data from non-existent page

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


#### Example 1: insert an employer in the API database
```php
  $list = $employers->put('EMPLOYER NAME', SECTOR_ID, 'COUNTRY_CODE'));
  print_r($list);
```
Note:
* SECTOR_ID has to be a valid sector from the sector getList() endpoint
* COUNTRY_CODE has to match a valid ISO 3166-1 code (2-letter country codes) ([Wikipedia info](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)) 
###### Response

```
Array ( 
  [type] => response 
  [total] => 1 
  [data] => Array ( 
    [0] => Array ( 
      [tw_id] => 'TAW_ID'
      [name] => 'EMPLOYER NAME'
      [created_at] => yyyy-mm-dd hh:mm:ss 
      [updated_at] => yyyy-mm-dd hh:mm:ss 
      [logo_url] => 'url' 
      [sector_id] => SECTOR_ID 
      [sector_name] => 'SECTOR NAME'
      [career_link] => ''
      [employer_label] => {TYPE_OF_LABEL} (if any) 
      [employer_label_url] => {URL_TO_LABEL} (if any)
    ) 
  ) 
) 
```

#### Example 2: insert an employer that is already in the API database
```php
  $list = $employers->put('EMPLOYER NAME', SECTOR_ID, 'COUNTRY_CODE'));
  print_r($list);
```
###### Response

```
Array ( 
  [type] => error 
  [message] => Validation failed: Country code for this employer already exists
) 
```

***

## [search()](Employers#search)

#### Example 1: perform a search by employer name. 

```php
  $search = ['employer_name' => 'robusta'];
  $list = $employers->search($search);
  print_r($list);
```
###### Response

```
Array ( 
  [type] => response 
  [total] => 6 
  [data] => Array ( 
    [0] => Array ( 
      [tw_id] => robusta_eg 
      [employer_name] => robusta 
      [country_code] => EG 
      [country_name] => Egypt 
      [average_ratings] => 3.7 
    )
    [...]
    [5] => Array ( 
      [tw_id] => robusta_gb 
      [employer_name] => robusta 
      [country_code] => GB 
      [country_name] => United Kingdom 
      [average_ratings] => 4.1 
    ) 
  )
) 
```


#### Example 2: perform a search by country code. 

```php
  $search = ['country_code' => 'FR'];
  $list = $employers->search($search);
  print_r($list);
```
###### Response

```
Array ( 
  [type] => response 
  [total] => 2 
  [data] => Array ( 
    [0] => Array ( 
      [tw_id] => igp_fr 
      [employer_name] => IGP 
      [country_code] => FR 
      [country_name] => France 
      [average_ratings] => 4.2 
    ) 
    [1] => Array ( 
      [tw_id] => robusta_fr 
      [employer_name] => robusta 
      [country_code] => FR 
      [country_name] => France 
      [average_ratings] => 4 
    ) 
  )
) 
```

#### Example 3: perform a search by employer name and country code. 

```php
  $search = ['employer_name' => 'robusta', 'country_code' => 'FR'];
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
      [tw_id] => robusta_fr 
      [employer_name] => robusta 
      [country_code] => FR 
      [country_name] => France 
      [average_ratings] => 4 
    ) 
  )
) 
```

#### Example 4: perform a search by a parameter that will not match any results.

```php
  $search = ['employer_name' => 'NonExistentEmployerName'];
  $list = $employers->search($search);
  print_r($list);
```
###### Response

```
Array ( 
  [type] => error 
  [message] => Error in API request. Response is empty. 
)
```