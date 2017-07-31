# RocketFieldSet 
RocketFieldSet is typically used to specify model meta inside a RocketModel.

## General
The mentioned functional all return a descendant of type `EditableField` or `RelationField`. Generally speaking, the following fluent setters are available:

```php
 ->setShortLabel('Email')
 ->optional(true) //or false
 ->validate... //Fully described below
```
* Short labels are used whenever space are limited (like in tables).
* Fields are required by default, so set `optional(true)`

## Field types
The different field types already have default displayQueryOperators. You can add more like this` $this->addDisplayQueryOperator(FieldFilter::EQ)`. Many of them have default validators too.

### Text fields
Normal text inputs.
```php
$meta->text($fieldName, $label)
```
Returns a RocketTextField instance.

### Rich Text fields
HTML inputs
```php
$meta->richText($fieldName, $label)
```
returns RocketRichTextField instance

### Long Text fields
Textarea inputs (not rich)
```php
$meta->longText($fieldName, $label)
```
returns RocketLongTextField instance

### Boolean inputs
```php
$meta->bool($fieldName, $label, $trueValue='Yes', $falseValue='No')
```

### Enum inputs
```php
$meta->enum($fieldName, $label)
->addValue($id,$text)
->addValue($id,$text)
->addValue($id,$text);
```
Add all values with addValue.

### Currency inputs
```php
$meta->currency($fieldName, $label, $currencySymbol)
```
Pre-validated as decimal (2).

### Number inputs
```php
$meta->number($fieldName, $label)
```
Pre-validated as numeric.

### Date and time

```php
->date($fieldName, $label='Date')
->time($fieldName, $label='Time')
->dateTime($fieldName, $dateLabel, $timeLabel)
```
All three these types are stored as timestamps. DateTime creates 2 inputs in rocketform, one for the date and the other for the time.

## Relationship field types
All extending `RelationField` through `BelongsToManyField` or `BelongsToField`.

### Select
For belongsTo relationships
```php
->select($relationshipName, $label)
```

### Multi-select
For belongsToMany relationships
```php
->multiSelect($relationshipName, $label)
```
You can use `validateMinCount` and `validateMaxCount` to set min and max number of items selected.

### File
belongsTo with the file table. Creates a single file uploader.

```php
->file($relationshipName, $label='File')
->processFileWith(function($file_contents){
//must return
return $file_contents;
});
```
Be careful with the fileprocessor, this causes the file to be loaded into memory entirely, which might be a problem for very large files.

### Files
For belongsToMany relations with the file table. This creates a multi-uploader.
```php
->files($fieldName, $label, $fileOrder=true, $fileOrderField='fileorder')
```
The fileOrderField is a pivot column that stores the order when dragging files.
You can use `validateMinCount` and `validateMaxCount` to set min and max number of files.
Fileprocessor also works here

### Image
belongsTo with the file table for images. This creates a single uploader, displays images and previews, and will handle thumbnails too.
```php
->image($relationshipName, $label='Image')
->withThumbnail($thumbnailMaxWidth,$thumbnailMaxHeight)
->setMaxHeight($maxHeight)
->setMaxWidth($maxWidth)
->processImageWith(function(Image $image){
 //Intervention Image object
//Must return
return $image;
});
```

### Images
For belongsToMany relations with the file table for images. This creates a multi-uploader, displays images and previews, and will handle thumbnails too.
```php
->images($fieldName, $label, $fileOrder=true, $fileOrderField='fileorder')
->withThumbnail($thumbnailMaxWidth,$thumbnailMaxHeight)
->setMaxHeight($maxHeight)
->setMaxWidth($maxWidth)
->processImageWith(function(Image $image){
 //Intervention Image object
//Must return
return $image;
});
```
The fileOrderField is a pivot column that stores the order when dragging files.
You can use `validateMinCount` and `validateMaxCount` to set min and max number of files.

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

Server side validators could also be specified as closure functions:
```php
 ->validateServerSide(function($value,$person,$formData){
                 $query=Fakeperson::whereEmail($value);
                 if($person){
                     $query->where('fakepersonid','!=',$person->fakepersonid);
                 }
                 if($query->count()==0){
                     return true;
                 }else{
                     return 'The email address already exists.';
                 }
             })
```
It receives the column value `$value`, $model and the full form data as the 3rd parameter.
It should return true or a message.



