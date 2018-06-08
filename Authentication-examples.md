* [getApiLang()](#getapilang)
* [getApiNewReviewUrl()](#getapinewreviewurl)
* [getApiMail()](#getapimail)
* [getApiPartnerId()](#getapipartnerid)
* [getApiToken()](#getapitoken)
* [getApiUrl()](#getapiurl)
* [initialize()](#initialize)
* [isValidAuth()](#isvalidauth)

***

## [getApiLang()](BasicAuth#getapilang)
#### Example 1:

```php
$lang = $auth->getApiLang();
printf('Lang of the API is: %s', $lang);
```
###### Response


```
Lang of the API is: en
```


## [getApiNewReviewUrl()](BasicAuth#getapinewreviewurl)
#### Example N:

```php
```
###### Response


```
```
## [getApiMail()](BasicAuth#getapimail)
#### Example N:

```php
```
###### Response


```
```


## [getApiPartnerId()](BasicAuth#getapipartnerid)
#### Example N:

```php
```
###### Response


```
```


## [getApiToken()](BasicAuth#getapitoken)
#### Example N:

```php
```
###### Response


```
```


## [getApiUrl()](BasicAuth#getapiurl)
#### Example N:

```php
```
###### Response


```
```


## [initialize()](BasicAuth#initialize)
#### Example N:

```php
```
###### Response


```
```


## [isValidAuth()](BasicAuth#isvalidauth)
#### Example 1:

```php
$apiauth = new CapqiAuth();
$auth    = $apiauth->newAuth(array('email'=> {VALID_EMAIL}, 'password'=> {VALID_PASSWORD}, 'access_token'=>''), 'BasicAuth');
$res = $auth->isValidAuth();
print_r($res);
```
###### Response


```
1
```


#### Example 2:

```php
$apiauth = new CapqiAuth();
$auth    = $apiauth->newAuth(array('email'=> {WRONG_EMAIL}, 'password'=> {WRONG_PASSWORD}, 'access_token'=>''), 'BasicAuth');
$res = $auth->isValidAuth();
print_r($res);
```
###### Response


```
0
```