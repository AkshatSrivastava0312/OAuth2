# OAuth2 Spring Boot Demo

A Spring Boot 4 application that demonstrates OAuth 2.0 login with Google and Microsoft Azure. All API routes require authentication and expose the signed-in user's name or profile attributes.

## Technology

- Java 25
- Spring Boot 4.2.1
- Spring Security OAuth2 Client
- Maven Wrapper

## Endpoints

| Endpoint | Authentication | Response |
| --- | --- | --- |
| `/api/greet` | Required | A greeting containing the user's name |
| `/api/profile` | Required | The OAuth2 user's profile attributes |
| `/oauth2/authorization/google` | Starts login | Redirects to Google |
| `/oauth2/authorization/azure` | Starts login | Redirects to Microsoft Azure |

Any unauthenticated request is redirected to the OAuth2 login flow.

## Prerequisites

- JDK 25
- A Google OAuth 2.0 client
- A Microsoft Entra ID (Azure AD) app registration

Create OAuth2 applications for the local callback URL:

- Google: `http://localhost:8080/login/oauth2/code/google`
- Azure: `http://localhost:8080/login/oauth2/code/azure`

For a deployed application, replace `http://localhost:8080` with the application's public `BASE_URL`.

## Configuration

Set the following environment variables before starting the application:

| Variable | Description |
| --- | --- |
| `GOOGLE_CLIENT_ID` | Google OAuth2 client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth2 client secret |
| `AZURE_CLIENT_ID` | Microsoft application (client) ID |
| `AZURE_CLIENT_SECRET` | Microsoft client secret |
| `AZURE_TENANT_ID` | Microsoft directory (tenant) ID |
| `BASE_URL` | Public application base URL, for example `http://localhost:8080` |

### Windows PowerShell

```powershell
$env:GOOGLE_CLIENT_ID="your-google-client-id"
$env:GOOGLE_CLIENT_SECRET="your-google-client-secret"
$env:AZURE_CLIENT_ID="your-azure-client-id"
$env:AZURE_CLIENT_SECRET="your-azure-client-secret"
$env:AZURE_TENANT_ID="your-azure-tenant-id"
$env:BASE_URL="http://localhost:8080"
```

### macOS and Linux

```bash
export GOOGLE_CLIENT_ID="your-google-client-id"
export GOOGLE_CLIENT_SECRET="your-google-client-secret"
export AZURE_CLIENT_ID="your-azure-client-id"
export AZURE_CLIENT_SECRET="your-azure-client-secret"
export AZURE_TENANT_ID="your-azure-tenant-id"
export BASE_URL="http://localhost:8080"
```

## Run the Application

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

macOS and Linux:

```bash
./mvnw spring-boot:run
```

Open `http://localhost:8080/api/greet` or `http://localhost:8080/api/profile` in a browser and complete the provider login.

## Tests

The application test requires OAuth2 environment variables because Spring loads the client registrations during application-context startup.

Windows:

```powershell
.\mvnw.cmd test
```

macOS and Linux:

```bash
./mvnw test
```

## Build a JAR

Windows:

```powershell
.\mvnw.cmd clean package
```

The packaged application is generated in `target/oauth2-1.0.0.jar`.
