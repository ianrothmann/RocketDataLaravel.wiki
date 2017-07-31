# RocketFieldSet 
RocketFieldSet is typically used to specify model meta inside a RocketModel.

## General
The mentioned functional all return a descendant of type `EditableField` or `RelationField`. Generally speaking, the following fluent setters are available:

```php
 ->setShortLabel('Email')
 ->
```

## Text fields

```php
$meta->text($fieldName, $label)
->
```

Returns a RocketTextField instance.



