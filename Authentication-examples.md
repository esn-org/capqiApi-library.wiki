* [getApiLang()](#getapilang)
* [getApiNewReviewUrl()](#getapinewreviewurl)
* [getApiMail()](#getapimail)
* [getApiPartnerId()](#getapipartnerid)
* [getApiToken()](#getapitoken)
* [getApiUrl()](#getapiurl)
* [getHttpCode()](#gethttpcode)
* [getHttpResponseMesagge()](#gethttpresponsemesagge)
* [initialize()](#initialize)
* [isValidAuth()](#isvalidauth)

***

## [getApiLang()](BasicAuth#getapilang)
#### Example 1: retrieve the language code the API connection has been set to.

```php
$lang = $auth->getApiLang();
printf('Lang of the API is: %s', $lang);
```
###### Response

```
Lang of the API is: en
```


## [getApiNewReviewUrl()](BasicAuth#getapinewreviewurl)
#### Example 1: retrieve the review URL.

```php
$res = $auth->getApiNewReviewUrl();
print_r ($res);
```
###### Response

```
https://transparencyatwork.org/partners/{YOUR-PARTNER-ID}/reviews/new
```
## [getApiMail()](BasicAuth#getapimail)
#### Example 1: retrieve the email used to authenticate this API connection.

```php
$res = $auth->getApiMail();
print_r ($res);
```
###### Response


```
{YOUR_EMAIL}@{DOMAIN}.{EXT}
```


## [getApiPartnerId()](BasicAuth#getapipartnerid)
#### Example 1: retrieve the partner ID.

```php
$res = $auth->getApiPartnerid();
print_r ($res);
```
###### Response


```
{YOUR-PARTNER-ID}
```


## [getApiToken()](BasicAuth#getapitoken)
#### Example 1: retrieve the connection access token.

```php
$res = $auth->getApiToken();
print_r ($res);
```
###### Response


```
{YOUR_TOKEN}
```


## [getApiUrl()](BasicAuth#getapiurl)
#### Example 1:

```php
$res = $auth->getApiUrl();
print_r ($res);
```
###### Response


```
{URL_OF_THE_API}
```

## getHttpCode()
This is mainly a function for debug and/or log purposes
#### Example 1:

```php
$res = $auth->getHttpCode();
print_r ($res);
```
###### Response


```
200
```
The HTTP status code returned in this function follow the HTTP/1.1 standard ([Wikipedia explanation](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) )


## getHttpResponseMesagge()
This is mainly a function for debug and/or log purposes
#### Example 1:

```php
$res = $auth->getHttpResponseMesagge();
print_r ($res);
```
###### Response


```
Logged successfuly using mail/pass via API
```
This functions returns a string that can be used for debugging purposes. 

## [initialize()](BasicAuth#initialize)
#### Example 1: result of a valid authentication.

```php
//The function is not called directly. It has to be initialized from the declaration of the Auth class
$apiauth = new CapqiAuth();
$auth    = $apiauth->newAuth(array('email'=> {VALID_EMAIL}, 'password'=> {VALID_PASSWORD}), 'BasicAuth');
var_dump($auth);
```
###### Response
And this is the content of the object that handles the connection authentication.


```
object(Capqi\Auth\BasicAuth)[3]
  private '_email' => string '{YOUR_EMAIL}' (length=XX)
  private '_password' => string '{YOUR_PASSWORD}' (length=XX)
  public '_url' => string 'https://transparencyatwork.org/en/api/partners/v1/' (length=XX)
  protected '_lang' => string 'en' (length=2)
  protected '_access_token' => string '{YOUR_TOKEN}' (length=XX)
  protected '_partner_id' => string '{YOUR_PARTNER_ID}' (length=XX)
  protected '_new_review_url' => string 'https://transparencyatwork.org/partners/{YOUR_PARTNER_ID}/reviews/new' (length=XX)
  protected '_endpoint' => string 'sign_in' (length=7)
  protected '_httpResponseCode' => int 200
  protected '_httpResponseMessage' => string 'Logged successfuly using mail/pass via API' (length=42)
  protected '_debug' => boolean false
```

#### Example 2: result of an invalid authentication (wrong email or password).


```php
//The function is not called directly. It has to be initialized from the declaration of the Auth class
$apiauth = new CapqiAuth();
$auth    = $apiauth->newAuth(array('email'=> {WRONG_EMAIL}, 'password'=> {WRONG_PASSWORD}), 'BasicAuth');
var_dump($auth);
```
###### Response
And this is the content of the object that handles the connection authentication.


```
object(Capqi\Auth\BasicAuth)[3]
  private '_email' => string '{YOUR_EMAIL}' (length=XX)
  private '_password' => string '{YOUR_PASSWORD}' (length=XX)
  public '_url' => string 'https://transparencyatwork.org/en/api/partners/v1/' (length=XX)
  protected '_lang' => string 'en' (length=2)
  protected '_access_token' => null
  protected '_partner_id' => null
  protected '_new_review_url' => null
  protected '_endpoint' => string 'sign_in' (length=7)
  protected '_httpResponseCode' => int 401
  protected '_httpResponseMessage' => string 'Unauthorized' (length=12)
  protected '_debug' => boolean false
```

#### Example 3: result of an invalid authentication initialized with a not supported language.

```php
//The function is not called directly. It has to be initialized from the declaration of the Auth class
$apiauth = new CapqiAuth();
$auth    = $apiauth->newAuth(array('email'=> 'VALID_EMAIL', 'password'=> 'VALID_PASSWORD', 'lang' => 'it'), 'BasicAuth');
$lang = $auth->getApiLang();
printf('Lang of the API is: %s', $lang);
```
###### Response
In case of unsupported language, the connection defaults to English.

```
Lang of the API is: en
```


## [isValidAuth()](BasicAuth#isvalidauth)
#### Example 1: check authentication of a valid connection.

```php
$apiauth = new CapqiAuth();
$auth    = $apiauth->newAuth(array('email'=> {VALID_EMAIL}, 'password'=> {VALID_PASSWORD}), 'BasicAuth');
$res = $auth->isValidAuth();
print_r($res);
```
###### Response
Authentication is successful

```
1
```


#### Example 2: check authentication of an invalid connection.

```php
$apiauth = new CapqiAuth();
$auth    = $apiauth->newAuth(array('email'=> {WRONG_EMAIL}, 'password'=> {WRONG_PASSWORD}), 'BasicAuth');
$res = $auth->isValidAuth();
print_r($res);
```
###### Response
Authentication failed.


```
0
```