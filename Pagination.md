[Previous: Scopes](scopes) - 
[Next: Factories](factories)

# Pagination

Simple pagination works with the `paginate` method, where we need to specify the page number and the limit by page, like

```
$page = 1;
$tickets = $user->tickets->paginate($page,5);
```

[Previous: Scopes](scopes) - 
[Next: Factories](factories)