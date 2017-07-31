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

Model meta is specified in a function inside the model. Rocket model requires its implementation.

```php
public function modelMeta(RocketFieldSet $meta){
...
}
```