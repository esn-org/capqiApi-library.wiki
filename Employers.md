The `Employers` class will allow the developer to get the list of the employers, the individual data of each one, perform search or add new employers.

We can declare this class by executing the following PHP code
```php
$api       = new CapqiApi();
$employers = $api->newCollection('employers', $auth);
```

As we can see, we need as second parameter the `$auth` object that is returned after executing the Auth functions.
If there is no errors, after executing the previous code, we will have the object `$employers` and access to the following functions:

* [get()](#get)
* [getList()](#getlist)
* [getListPage()](#getlistpage)
* [put()](#put)
* [search()](#search)


Next, we will explain in detail each of the functions, the parameters accepted and the data returned when executed.


***


## get()

#### Description
> This function returns the data of a certain employer


#### Parameter(s)
|Key|Type|Description|
|----|----|----|
|Id\*|String|The ID of the employer we want to get the information|

> Parameter with * is mandatory. Otherwise, you can omit it and the default value will be used

#### Execution

```php
$employers->get('ID_EMPLOYER');
```

#### Response

```php
Array ( 
  //Type of the response
  'type'  => STRING,
  //Number of values returned in this response (inside data array)
  'total' => INTEGER, 
  //Each element of this array is again an array following explained
  'data'  => ARRAY(Array),
)
```
Structure of each element inside `data` index in the response

|Key|Value|
|----|----|
|tw_id|String|
|employer_name|String|
|country_code|String (2-digits ISO code)|
|country_name|String|
|average_ratings|Float|
|avg_learning_experience|Float|
|avg_supervision_guidance|Float|
|avg_work_environment|Float|
|avg_career_development|Float|
|avg_offer_and_contract|Float|
|avg_compensation_benefits|Float|
|number_of_employee_range|String|
|recommended_employer_percentage|Float|
|average_payment_amount|Float|
|sector_name|String|
|total_reviews|Integer|
|profile_url|String|
|employer_label|String\|Empty|
|employer_label_url|String\|Empty|

If the `id` parameter is missing, then `total` will be 0 and `data` will be empty

In the [examples page](Employers-examples) you can check how this function is executed with some code snippet

***

## getList()

#### Description
> This function returns the list with all the employers


#### Parameter(s)
> No parameters needed

#### Execution

```php
$employers->getList();
```

#### Response
```php
Array ( 
  //Type of the response
  'type'  => STRING,
  //Number of values returned in this response (inside data array)
  'total' => INTEGER, 
  //Each element of this array is again an array following explained
  'data'  => ARRAY(Array),
)
```
Structure of each element inside `data` index in the response

|Key|Value|
|----|----|
|tw_id|String|
|employer_name|String|
|country_code|String (2-digits ISO code)|
|country_name|String|
|average_ratings|Float|

In the [examples page](Employers-examples) you can check how this function is executed with some code snippet


***

## getListPage()

#### Description
> This function returns the list with all the employers inside a paginated list


#### Parameter(s)
|Key|Type|Default Value|Description|
|----|----|----|---|
|page|Integer|1|The page we want to get the list of employers from|
|items|Integer|15|The number of items (employers) we want to get|

> Parameter with * is mandatory. Otherwise, you can omit it and the default value will be used

#### Execution

```php
$employers->getListPage();
```

#### Response
```php
Array ( 
  //Type of the response
  'type'  => STRING,
  //Number of values returned in this response (inside data array)
  'total' => INTEGER, 
  //Each element of this array is again an array following explained
  'data'  => ARRAY(Array),
)
```
Structure of each element inside `data` index in the response

|Key|Value|
|----|----|
|tw_id|String|
|employer_name|String|
|country_code|String (2-digits ISO code)|
|country_name|String|
|average_ratings|Float|

In the [examples page](Employers-examples) you can check how this function is executed with some code snippet

***

## put()

#### Description
> This function creates a new employer with the information submitted


#### Parameter(s)
|Key|Type|Description|
|----|----|----|
|name\*|String|The name of the employer to create|
|sector\*|Integer|The sector where the employer operates on (from the sector list)|
|country\*|String|The country code (2-digits ISO format) of the country where the employer is from|

> Parameter with * is mandatory. Otherwise, you can omit it and the default value will be used

#### Execution

```php
$employers->put('NAME', VALUE, 'COUNTRY_CODE');
```

#### Response
```php
Array ( 
  //Type of the response. Possible values are 'response' OR 'error'
  'type'  => STRING,
  //Number of values returned in this response (inside data array)
  'total' => INTEGER, 
  //Each element of this array is again an array following explained
  'data'  => ARRAY(Array),
  //If type is 'response', then 'data' is replaced by 'message' and contains the error message
  'message' => STRING,
)
```
Structure of each element inside `data` index in the response

|Key|Value|
|----|----|
|tw_id|String|
|name|String|
|created_at|Date|
|updated_at|Date|
|logo_url|String|
|sector_id|Integer|
|sector_name|String|
|career_link|String\|Empty|
|employer_label|String\|Empty|
|employer_label_url|String\|Empty|

In the [examples page](Employers-examples) you can check how this function is executed with some code snippet



***

## search()

#### Description
> This function performs a search inside the employers according to the selected parameters


#### Parameter(s)
|Key|Type|Description|
|----|----|----|
|parameters\*|Array|Parameters for the search. Supported keys are: 'employer_name', 'country_code' (you can use any of them or both together)|

> Parameter with * is mandatory. Otherwise, you can omit it and the default value will be used

#### Execution

```php
$employers->search(['country_code' => 'BE']);
```

#### Response
```php
Array ( 
  //Type of the response. Possible values are 'response' OR 'error'
  'type'  => STRING,
  //Number of values returned in this response (inside data array)
  'total' => INTEGER, 
  //Each element of this array is again an array following explained
  'data'  => ARRAY(Array),
  //If type is 'response', then 'data' is replaced by 'message' and contains the error message
  'message' => STRING,
)
```
Structure of each element inside `data` index in the response

|Key|Value|
|----|----|
|tw_id|String|
|employer_name|String|
|country_code|String (2-digits ISO code)|
|country_name|String|
|average_ratings|Float|


In the [examples page](Employers-examples) you can check how this function is executed with some code snippet
