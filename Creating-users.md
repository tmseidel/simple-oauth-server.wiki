A user is a very important entity. Users are grouped together by `Organization`s. The have also a list of scopes that describe the user's grants and a list of applications. These applications can login the user and create a token that can be used to authorize the user.

## Create a new user
To create a new user use the command `create-user`.

<img width="700" alt="create-user" src="https://user-images.githubusercontent.com/192797/164984821-89fd723b-8f8d-4ad8-80e1-bc0eb55e7057.png">

## Assigning the user to scopes and applications
Users have multiple scopes. That means they are authorized to use a dedicated feature on a resource server. To assign several scopes to an user use the command `assign-scopes-to-user`

<img width="698" alt="assign_scope_to_user" src="https://user-images.githubusercontent.com/192797/164995726-93f3f248-c2a9-4853-a50e-2f50a7130730.png">


For a successful authorization on the resource-server users must assigned to applications, that means they are authorized to use the application in general.
To assign an application (or several applications) to an user use the command `assign-applications-to-user`

<img width="698" alt="assign_apps_to_user" src="https://user-images.githubusercontent.com/192797/164995920-17b92ef0-8791-4b69-987a-3ca59f47db14.png">



