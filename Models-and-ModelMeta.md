# RocketModel
The RocketModel trait is required to use RocketData on a model.
In the model, specify:
`use RocketModel`

Once the trait is used, be sure to specify ModelMeta and a record descriptor.

## Record descriptor
A row descriptor is the name of the field, that best describes the row. For instance, for a `user` table, it would be `name`.

At the top, where you would specify other model properties like timestamps etc. 

```php
  public $recordDescriptor='name';
```

where name is the fieldname / column in the database.

## ModelMeta
Model meta is specified in a function inside the model. Rocket model requires its implementation. For each field in the model, you can specify its label, data type, default validators and other properties. This is not only done for database columns, but also for relationships.

```php
public function modelMeta(RocketFieldSet $meta){
$meta->text('name','Name');
$meta->text('mobile','Mobile number')
             ->setShortLabel('Mobile');
...
}
```

For more information, see [RocketFieldSet documentation](https://github.com/ianrothmann/RocketDataLaravel/wiki/RocketFieldSet).

## Example

```php
 public function modelMeta(RocketFieldSet $meta){
        $meta->text('name','Name');

        $meta->text('email','Email address')
             ->validateEmail()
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
             ->setShortLabel('Email');



        $meta->text('mobile','Mobile number')
             ->setShortLabel('Mobile');

        $meta->text('city','City');
        $meta->richText('country','Country');
        $meta->longText('address','Address');

        $meta->currency('longitude','Balance', 'R');
        $meta->dateTime('lastpaid','Last paid date', 'Last paid time');
        $meta->date('contractfrom','Contract from');
        $meta->time('startswork','Starts work at')
             ->setShortLabel('starts');

        $meta->bool('isadmin','Administrator');
        $meta->select('company','Current company');
        $meta->image('profilepic','Profile Picture')
             ->withThumbnail(256,256);


        $meta->files('files','Attachments');
        $meta->multiSelect('companyhistory','Companies worked at');
        //$meta->dateTime('lastpaid','Last paid date','Last paid time');
    }
```

