# Display State
* Filters are specified in an array, each item is linked with `AND`, items sub-arrays is linked with `OR`.
```javascript
 const state={
                  pageNumber : 1,
                  pageSize : 10,
                  orderBy : [
                      {fieldId:'name','direction':'asc'},
                      {fieldId:'email','direction':'desc'},
                  ],
                  filters : [
                      {fieldId:'name',operator:'startswith',value:'A'},
                      {fieldId:'company.companyname',operator:'containt',value:'A'},
                      [{fieldId:'name',operator:'startswith',value:'A'},
                          {fieldId:'company.companyname',operator:'containt',value:'A'}]
                  ]
                };
```

# Handling the Query
```php
       $request->get('state');
        $state=DisplayState::hydrate($request->get('state'));

        $handler=new QueryHandler($def,$state);
        return $handler->getResult();

```

The query result looks like this:

```json
{
    "totalRowCount": 41,
    "pageNumber": 1,
    "pageSize": 10,
    "data": [
      {
        "fakepersonid": 821,
        "name": "Aaliyah Fritsch",
        "email": "joel.renner@hotmail.com",
        "mobile": "+1-390-989-1859",
        "city": "Padbergberg",
        "address": "1828 Roob Ville Suite 025\nPort Landen, MO 90899",
        "country": "Comoros",
        "latitude": "-46.89",
        "longitude": "-178.76",
        "contractfrom": "1970-09-15 03:22:32",
        "lastpaid": "1975-07-24 02:04:55",
        "startswork": "2010-02-24 05:03:36",
        "isadmin": 0,
        "profilepicid": 22836,
        "fakecompanyid": 5,
        "supervisorid": 820,
        "created_at": "1980-03-01 06:19:09",
        "updated_at": "1970-05-14 10:59:05",
        "company": {
          "fakecompanyid": 5,
          "companyname": "Wiza-Hintz",
          "contractmonths": 27
        }
      },
      {
        "fakepersonid": 930,
        "name": "Abe Ullrich",
        "email": "greenholt.bertha@buckridge.net",
        "mobile": "+1.791.625.7602",
        "city": "O'Connerfurt",
        "address": "278 Abel Wall Apt. 309\nEast Abelfurt, MI 33260",
        "country": "Northern Mariana Islands",
        "latitude": "-68.97",
        "longitude": "115.32",
        "contractfrom": "2016-05-09 10:56:14",
        "lastpaid": "1975-01-07 15:32:47",
        "startswork": "1973-08-07 04:57:50",
        "isadmin": 0,
        "profilepicid": 23254,
        "fakecompanyid": 38,
        "supervisorid": 929,
        "created_at": "1986-02-21 05:25:22",
        "updated_at": "1996-06-16 08:34:35",
        "company": {
          "fakecompanyid": 38,
          "companyname": "Schowalter LLC",
          "contractmonths": 16
        }
ETC.
```