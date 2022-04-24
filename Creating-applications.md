To use **simple-oauth-server** with your application, you have to register an application. In terms of the OAuth2-Protocol an application can be translated into a resource-server, a software that is protected from unauthorized access. **simple-oauth-server** supports currently three types of application
* **M2M** Machine-2-Machine applications are for example command-line tools or IOT-devices that have no interactive interface. They use the [Client-Credential-Flow](https://github.com/tmseidel/simple-oauth-server/wiki/Client-Credential-Flow)
* **Webapplications** Traditional applications that are running on a server, they use the [Authorization-Flow](https://github.com/tmseidel/simple-oauth-server/wiki/Authorization-Flow)
* **Single-Page-Applications/Desktop Apps** Single Page applications or Desktop applications where the logic is executed on client-side (either in a webbrowser or as native application), they use the [Authorization-Flow with PKCE](https://github.com/tmseidel/simple-oauth-server/wiki/Authorization-Flow)

## Create a new application
To create a new application you can use the command `create-application`. Please see the help for the list of required parameter to execute this command.

<img width="701" alt="create-application" src="https://user-images.githubusercontent.com/192797/164947359-0989b76e-e512-4ad9-996a-19ac4cf72307.png">

For the different application-types you have to specify either `M2M` to use the Client-Credential-Workflow, `REGULAR` for the Authorizaton-Flow and `SPA` for the Authorization-Flow with PKCE. Multiple login-urls can be inserted by specifying a comma-separated list.

