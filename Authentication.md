If you want to add authentication to your service, simply write a class to implement the `IAuthValidator` interface. This has just one method, `GetUserFromContext`, which returns a UserIdentity object created from the incoming `NancyContext` data.

Our default implementation of this is specific to Auth0 and includes a basic caching component to avoid having to decrypt a payload for every single request, as `IAuthValidator.GetUserFromContext` is called for every request to add user information to the incoming payload.

If you are using the VersionModule from Cimpress.Nancy then it's important to have your own implementation of IAuthValidator, as VersionModule uses the data provided by the UserIdentity to determine whether a user is allowed to access the given resource/endpoint.