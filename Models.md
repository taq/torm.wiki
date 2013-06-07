## Defining and including

[Previous: Installing)(installing) - 
[Next: Validations](validations)

Define your models where you want like

    <?php
        class User extends TORM\Model {};
        User::setOrder("name");
    ?>

Include them and use like

    <?php
        // this will search for user with id 1
        $user = User::find(1);

        // this will create a new user
        $user = new User();
        $user->name  = "John Doe";
        $user->email = "john@doe.com";
        $user->level = 1
        $user->save();
    ?>

## Models methods

* **setTableName(order)** - The default behaviour is use the name of the current class with a 's' on the end (all right, lacks a lot of pluralization but we're starting simple). Change to the table name you want.
* **setOrder(order)** - Default sort order.
* **setPK(pk)** - Primary key column. Defaults to id.
* **setIgnoreCase(boolean)** - Process all columns as lower case. Defaults to `true`.
* **updateAttributes(array)** - Update the attributes on a model and save it: `$user->updateAttributes(array("email"=>"iwishiwastaq@gmail.com","level"=>3))`

[Previous: Installing)(installing) - 
[Next: Validations](validations)