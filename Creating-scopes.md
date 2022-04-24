Scopes describes which grants are available with a specific login. Typically you introduce a scope if you have a function in your app that is accessible only with a given grant.

Scopes are referenced to two other entities: 1. Applications - That means that a special application can handle several scopes. 2. Users - A user has the ability to obtain an authorization with the given scope.

## Create a new scope
To create a new scope you can use the command `create-scope`

<img width="701" alt="create-scope" src="https://user-images.githubusercontent.com/192797/164983982-9efb85f0-a35c-4705-9464-1fe289177dc2.png">

## Assign the scope to an application
After you have created a scope you can assign them to an application. Use the command `assign-scopes-to-application`

<img width="705" alt="assign_scope_to_app" src="https://user-images.githubusercontent.com/192797/164984089-f28d25e0-ae09-4d62-8ce4-57463d728000.png">
