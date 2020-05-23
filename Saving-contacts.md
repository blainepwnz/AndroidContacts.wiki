Saving new contacts
-------------------

How to save contacts objects using library?

1. Create ContactData object or use yours

	```
    ContactData data = ContactDataFactory.createEmpty();
	```

2. Fill it with data

	```
    data.setCompositeName("Name");
    List<Email> emailList  = new ArrayList<>();
    //creates email with custom label
    emailList.add(new Email("hello@gmail.com", "custom label"));
    //creates email with home label
    emailList.add(new Email(context, "home_email@gmail.com", Email.TYPE_HOME));
    //creates email with default label
    emailList.add(new Email(context, "default@gmail.com"));
	```

3. Save data to phone

	```
    //this id is id of newly created contact
    int id = new ContactsSaverBuilder(context)
                          .saveContact(data);
	```

#### Note
To save list of contacts use:
```
int[] id = new ContactsSaverBuilder(context)
                         .saveContactsList(contactDataList);
```
