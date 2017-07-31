# RocketFieldSet 
RocketFieldSet is typically used to specify model meta inside a RocketModel.

## General
The mentioned functional all return a descendant of type `EditableField` or `RelationField`. Generally speaking, the following fluent setters are available:

```php
 ->setShortLabel('Email')
 ->
```
## Field types
```php
->text($fieldName, $label)
->dateTime($fieldName, $dateLabel, $timeLabel)
```
## Text fields

```php
$meta->text($fieldName, $label)
->
```

Returns a RocketTextField instance.

## Validators
The following client side validators are available on EditableField:

```php
->validateDateAfter($dateAfter) //yyyy-mm-dd
->validateDateBefore($date) //yyyy-mm-dd
->validateDateBetween($dateBegin,$dateEnd) //yyyy-mm-dd
->validateDateFormat($format)
->validateAlpha()
->validateAlphaDash() //Alpha with -
->validateAlphaNum()
->validateNumeric()
->validateEmail()
->validateBetween($min,$max) 
->validateConfirmed($otherfieldname)
->validateDecimals($num_decimals) //The field under validation must be numeric and may contain the specified amount of decmial point.
->validateDigits($num) //The field under validation must be numeric and have the specified number of digits.
->validateIn($value_array)
->validateNotIn($value_array)
->validateUrl($domain)
->validateMin($num) // >= $min
->validateMax($num) // <= $max
->validateMinCount($count) //Validate array length >= $count
->validateMaxCount($count) //Validate array length <= $count
```



