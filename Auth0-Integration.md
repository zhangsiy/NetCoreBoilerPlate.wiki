### Follow below notes to integrate with Auth0

* Add "Auth0Configuration" class to "<APP>.Service/Configurations" folder
```
namespace DynamicDesign.Service.Configuration
{
    /// <summary>
    /// Configuration related to the Auth0 server
    /// </summary>
    public class Auth0Configuration
    {
        /// <summary>
        /// Authority for the token
        /// </summary>
        public string Authority { get; set; }

        /// <summary>
        /// Audience for the token
        /// </summary>
        public string Audience { get; set; }

        /// <summary>
        /// Client ID of this service
        /// This is used in the case where a part (e.g. Swagger) of this 
        /// service needs to gain authorization to the service itself
        /// </summary>
        public string ClientId { get; set; }
    }
}
```
* Add Auth0 configuration to appsettings.json
```
"Auth0": {
    "Authority": "<AUTH0 AUTHORITY>",
    "Audience": "<AUTH0 AUDIENCE>",
    "ClientId": "<AUTH0 CLIENT ID>"
}
```
* Setup Authentication in "Startup.cs"
  * Add below method
```
        private void AddAuthentication(IServiceCollection services, Auth0Configuration auth0Configuration)
        {
            services.AddAuthentication(options =>
            {
                options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
                options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;

            }).AddJwtBearer(options =>
            {
                options.Authority = auth0Configuration.Authority;
                options.Audience = auth0Configuration.Audience;
            });
        }
```
  * Update "Configure" method
```
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            // Register authentication
            app.UseAuthentication();
            
            ...
            
            app.UseSwaggerUI(c =>
            {
                c.SwaggerEndpoint("/swagger/v1/swagger.json", "<APP NAME> API V1");

                // Authentication
                Auth0Configuration auth0Config = new Auth0Configuration();
                Configuration.GetSection("Auth0").Bind(auth0Config);
                c.OAuthClientId(auth0Config.ClientId);
                c.OAuthAdditionalQueryStringParams(new
                {
                    audience = auth0Config.Audience
                });
            });  
        }
```
  * Now update "ConfigureServices" method
```
        public void ConfigureServices(IServiceCollection services)
        {
            ...

            // Authentication
            Auth0Configuration auth0Config = new Auth0Configuration();
            Configuration.GetSection("Auth0").Bind(auth0Config);

            // Swagger
            services.AddSwaggerGen(c =>
            {
                c.CustomSchemaIds(type => type.FullName);
                c.SwaggerDoc("v1", new Info { Title = "<APP NAME> API", Version = "v1" });

                // Try include documentation file, if found
                string docFile = GetXmlCommentsPath();
                if (File.Exists(docFile)) {
                    c.IncludeXmlComments(docFile);
                }

                // Authentication Hooks
                c.AddSecurityDefinition("auth0", new OAuth2Scheme
                {
                    Type="oauth2",
                    Flow = "implicit",
                    AuthorizationUrl = $"{auth0Config.Authority}authorize",
                });

                c.AddSecurityRequirement(new Dictionary<string, IEnumerable<string>>
                {
                    { "auth0", new List<string>() }
                });

                // Enable annotations, such as tags
                c.EnableAnnotations();
            });

            AddAuthentication(services, auth0Config);

            ...
        }
```