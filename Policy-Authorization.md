    private static AuthorizationPolicy _authorizationPolicy =>
        
        new AuthorizationPolicyBuilder()
            .RequireAuthenticatedUser()
            .RequireClaim("feature", "createaccount")
            .Build();

    private static AuthorizationPolicy _authorizationPolicyAction =>
        new AuthorizationPolicyBuilder()
            .RequireAuthenticatedUser()
            .RequireClaim("scope", "write")
            .Build();