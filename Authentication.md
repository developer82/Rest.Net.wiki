REST.NET tries to make authentication simple by hiding different authentication logic behind abstracted authentication objects, having left to you to only setup the right `Authenticator` for you.

Right now REST.NET support the following authentication types:
1. [Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication)
1. [OAuth2](https://oauth.net/2/)

## IAuthentication
Authnticator abstration objects are implementing the [IAuthentication](https://github.com/developer82/Rest.Net/blob/master/Rest.Net/Interfaces/IAuthentication.cs) interface. This interface includes only one method which receives the request from the `RestClient` and build the appropriate authentication headers.
As an example, you could have a look at the  [BasicAuthenticator](https://github.com/developer82/Rest.Net/blob/master/Rest.Net/Authenticators/BasicAuthenticator.cs) and [OAuth2Authenticator](https://github.com/developer82/Rest.Net/blob/master/Rest.Net/Authenticators/OAuth2Authenticator.cs) implementations that come with REST.NET.
If your application requires a special authentication, or one that is not yet supported by REST.NET you could implement your own using the `IAuthentication` interface.