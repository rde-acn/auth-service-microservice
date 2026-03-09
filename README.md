# auth-service-microservice

> <!-- DESCRIPTION:START -->
> OAuth 2.0 authentication microservice with JWT token generation, role-based access control, and multi-factor authentication support
> <!-- DESCRIPTION:END -->

---

<!-- AUTO-GENERATED: DO NOT EDIT BELOW THIS LINE -->

## 📋 AssetStatus
<!-- RDE_ASSET_STATUS:START -->
stage-proven1
<!-- END: RDE Asset Status -->

## 🗂️ AssetCategory
<!-- RDE_ASSET_CATEGORY:START -->
API
<!-- END: RDE Asset Category -->

## 🏷️ Category
<!-- ASSET_TYPE:START -->
Microservice
<!-- END: Asset Type -->

## 📝 Description
<!-- DESCRIPTION_SECTION:START -->
OAuth 2.0 authentication microservice with JWT token generation, role-based access control, and multi-factor authentication support
<!-- END: Description -->


## 🔄 SDLCPhase
<!-- SDLC_PHASE:START -->
Build
<!-- END: SDLC Phase -->

## 💻 Language
<!-- LANGUAGE:START -->
C#
<!-- END: Language -->

## 🛠️ Framework
<!-- FRAMEWORK:START -->
ASP.NET Core Web API
<!-- END: Framework -->

## 🔢 Version
<!-- VERSION:START -->
2.1.0
<!-- END: Version -->

## 🏷️ Tags
<!-- TAGS:START -->
`authentication` `oauth` `jwt` `security` `microservice` `api`
<!-- END: Tags -->

## 📄 License
<!-- LICENSE:START -->
MIT
<!-- END: License -->

## 🐙 GitHubSourceURL
<!-- GITHUB_SOURCE:START -->
rde-acn/auth-service-microservice
<!-- END: GitHub Source -->

## 📚 DocumentationURL
<!-- DOCUMENTATION_URL:START -->
https://github.com/rde-acn/auth-service-microservice/wiki
<!-- END: Documentation URL -->

## 💻 CodeSnippet
<!-- CODE_SNIPPET:START -->
```csharp
// Configure authentication service
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = Configuration["Jwt:Issuer"],
            ValidAudience = Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(Configuration["Jwt:Key"])
            )
        };
    });

// Generate JWT token
var token = new JwtSecurityToken(
    issuer: _config["Jwt:Issuer"],
    audience: _config["Jwt:Audience"],
    claims: claims,
    expires: DateTime.UtcNow.AddHours(1),
    signingCredentials: credentials
);
```
<!-- END: Code Snippet -->

## 📦 Dependencies
<!-- DEPENDENCIES:START -->
| Package | Version | Purpose |
|---------|---------|----------|
| Microsoft.AspNetCore.Authentication.JwtBearer | 8.0.0 | JWT authentication |
| System.IdentityModel.Tokens.Jwt | 7.3.1 | Token generation |
| BCrypt.Net-Next | 4.0.3 | Password hashing |
<!-- END: Dependencies -->

---

## ⏱️ Estimation
<!-- ESTIMATION:START -->
5 Days
<!-- END: Estimation -->

## 🕒 LastUpdated
<!-- LAST_UPDATED:START -->
2026-03-08 UTC
<!-- LAST_UPDATED:END -->

## 📅 CreatedOn
<!-- CREATED_ON:START -->
2026-03-08
<!-- END: Created On -->

⚙️ Installation
<!-- INSTALLATION:START -->
dotnet add package AuthService.SDK --version 2.1.0
 
<!-- END: Installation -->

