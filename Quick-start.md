Gradle Dependency
---------------------------
**Step 1.** Add it in your root build.gradle at the end of repositories:
```
allprojects {
    repositories {
         ...
         jcenter()
         }
    }
```
**Step 2.** Add the dependency
```
dependencies {
    implementation 'com.tomash:androidcontacts:1.14.0'
    }
```

Basic Usage
------------------

>The minimum API level supported by this library is API 15.
>Library is not handling 23+ API permissions.

Need to add permission to read contacts in manifest.
```
<uses-permission android:name="android.permission.READ_CONTACTS"/>
<uses-permission android:name="android.permission.WRITE_CONTACTS"/>
```

##### Basic usage
1. Get all contacts from android device
2. Get specific data from contacts
3. Querying inside contacts
4. Save new contacts
5. Managing blocked contacts

#### Type of fields you can get

* Phones
* Emails
* Addresses
* Groups
* Websites
* Nickname
* Note
* SIP
* Name
* Events
* Relations
* Photo
* Instant Messenger Addresses
* Lookup key
* Is favorite

Easiest way to get all data by one time:
```
 new ContactsGetterBuilder(ctx)
     .allFields()
     .buildList();
```
Filter by contacts only with numbers
```
 new ContactsGetterBuilder(ctx)
     .onlyWithPhones()
     .buildList();          
```

