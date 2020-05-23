Querying contacts
------------------

Easiest way to get all contacts at once:
```
 new ContactsGetterBuilder(ctx)
     .allFields()
     .buildList();
```
Get contacts only with numbers
```
 new ContactsGetterBuilder(ctx)
     .onlyWithPhones()
     .buildList();          
```

Query that gets all contacts with photo and containing sequence "abc" in name.
```
new ContactsGetterBuilder(ctx)
     .onlyWithPhotos()
     .addField(FieldType.EMAILS,FieldType.ADDRESS)
     .withNameLike("abc");
```              
 
Get contact with specific phone number.
firstOrNull returns only one Contact if found and null otherwise.
```
new ContactsGetterBuilder(ctx)
    .withPhone("123456789")
    .firstOrNull();   
```

Get contact by local contact id
```
ContactData contactData  = new ContactsGetterBuilder(ctx)
    .addField(FieldType.EMAILS, FieldType.ADDRESS, FieldType.NAME_DATA)
    .getById(123);
```    