[Previous: Collections](collections) - 
[Next: Factories](factories)

## Has many

We can use `has many` this way:

```
    <?php
        User::hasMany("tickets");
        $user = User::find(1);
        foreach($user->tickets as $ticket)
            echo "ticket number ".$ticket->id."\n";
    ?>
```

The `user` model will search the user who satisfies the condition (with `find(1)`), return it to the `$user` variable, where we can ask for the tickets collection. The `User` model search for a class with the same name as the relation (`tickets`), remove the final "s" to get the class name (if needed, we can use pluralization through inflections, please check the [models page](models)) and capitalize it. If we want to specify the correct class name, we can use:

```
    <?php
        User::hasMany("tickets",array("class_name"=>"Ticket"));
    ?>
```

To load results from `Ticket`, is searched on the tickets table for an attribute with the name of the current class (`User`), using lower case (if ignoring case), with `_id` appended on the end, on this case, `user_id`, and loaded all the tickets with the current `User` primary key value, on this case, `id`.

## Belongs to

We can use `belongsTo` this way:

```
    <?php
        Ticket::belongsTo("user");
        $ticket = Ticket::first();
        $user   = $ticket->user;
        echo $user->name;
    ?>
```

The same rules as `hasMany` are working, for class "pluralization" (you know what I mean). On the case above, `Ticket` will search for the current `user_id` attribute on the `id` attribute on table `users`.

# Has one

We can use `hasOne` this way:

```
    <?php
        User::hasOne("account");
        echo $user->account->number;
    ?>
```

The default behaviour is the `Account` table having a `user_id` attribute.

# Callbacks

With relations, we can use some callbacks with `save` and `destroy`. The *before* ones, if returning false, will invalidate the associated action, and the *after* ones will just be called after the action is executed.

1. **beforeSave(function)** (before `INSERT` and `UPDATE`) - Eval the function return and if it's true, the current object will be saved.
2. **afterSave(function)** - Called after the object is saved.
3. **beforeDestroy(function)** - Eval the function return and if it's true, the current object will be destroyed.
4. **afterDestroy(function)** - Called after the object is destroyed.

Example:

```
class User extends TORM\Model {
   public function before_save() {
      return true; // dummy return, should be a valid test
   }
   public function after_save() {
      return true; // dummy return, should be a valid test
   }
   public function before_destroy() {
      return true; // dummy return, should be a valid test
   }
   public function after_destroy() {
      return true; // dummy return, should be a valid test
   }
}
User::beforeSave("before_save");
User::afterSave("after_save");
User::beforeDestroy("before_destroy");
User::afterDestroy("after_destroy");
```

[Previous: Collections](collections) - 
[Next: Factories](factories)