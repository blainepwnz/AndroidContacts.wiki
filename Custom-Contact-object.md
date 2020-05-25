Using custom Contact object
------------------
**Consider using composition instead of inheritance.**  
This feature is going to be deprecated in future, because it is using reflection and affects performance.
 
How to use library with your custom contact class?
1. Inherit from ContactData
2. Add empty constructor

```
public class MyAwesomeContactObject extends ContactData {
    private String mySuperField;

    //Important to add empty constructor
    public MyAwesomeContactObject() {
    }

    //getters , setters , any logic you wish
}
```
##### How to use it after?
```
List<MyAwesomeContactObject> objects  = new ContactsGetterBuilder(ctx)
    .onlyWithPhones()
    .onlyWithPhotos()
    .withEmailLike("@gmail.com")
    .buildList(MyAwesomeContactObject.class);
```