Some methods, like `where`, returns `Collection` objects, which acts like **iterators**, using the `next` method or, with PHP 5.4 and above, the `foreach` loop:

    <?php
        $users = User::where(array("level"=>1));
        var_dump($users->next();

        $users = User::where(array("level"=>1));
        foreach($users as $user)
            var_dump($user);        
    ?>