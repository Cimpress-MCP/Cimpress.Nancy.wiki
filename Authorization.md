Once you've set your service up with an IAuthValidator implementation, the next step is to write an IAuthVerifier implementation that handles whether the user is authorized to access your service/route/endpoint.

The IAuthVerifier implementation you write will be injected into the AuthorizationModuleExtender, and will handle authorization related tasks before and after the request is handled.

For example let's look at the default AuthVerifier

    public class AuthVerifier : IAuthVerifier
    {
        public AuthVerifier()
        {
        }

        public Response HandleBefore(NancyContext context)
        {
            Response response = null;
            var user = context.CurrentUser as UserIdentity;
            if (user == null || !user.Valid)
            {
                response = HttpStatusCode.Unauthorized;
                if (!string.IsNullOrEmpty(AuthHeader))
                {
                    response = response.WithHeader("WWW-Authenticate", AuthHeader);
                }
            }

            return response;
        }

        public void HandleAfter(NancyContext context)
        {
            if (context.Response.StatusCode == HttpStatusCode.Unauthorized)
            {
                context.Response.ReasonPhrase = "Authentication Failed";
            }
        }

        public virtual string AuthHeader => string.Empty;
    }

Here we can see that before the route is reached, the AuthVerifier checks whether a UserIdentity has been assigned to the context.CurrentUser property. If there is no user, or the user object is not valid, then the handler returns a new Unauthorized response with a WWW-Authenticate header. Otherwise, the handler continues returning a null (effectively a no-op, see Nancy documentation for more details on how the Before pipeline works) and the user is able to access the route uninhibited.