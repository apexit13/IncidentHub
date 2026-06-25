# IncidentHub

A real-time incident management system built with .NET 10, React, and SignalR.

## 🚀 Features

- Real-time incident tracking with SignalR
- Permission-based authorization with role grouping (Admin, Responder, Viewer)
- Incident lifecycle management (New → Investigating → Identified → Monitoring → Resolved)
- Assignment tracking with user management
- Timeline history for all incident changes
- Responsive web interface

## 📸 Screenshots

### Incident Dashboard
<p align="center">
  <img src="./.github/screenshots/dashboard.png" alt="Incident Dashboard showing list of incidents with severity badges and status filters" width="800"/>
</p>

The dashboard provides a view of all incidents with filtering by status or searchable title and description. Incidents are ordered by severity.

---

### Incident Detail View
<p align="center">
  <img src="./.github/screenshots/incident-detail.png" alt="Incident detail view with timeline and metadata" width="400"/>
</p>

Each incident displays full details including description, severity, current status, assigned responder, and a complete timeline of all status changes and updates.

---

### Create New Incident
<p align="center">
  <img src="./.github/screenshots/create-incident.png" alt="Create incident form with title, description, and severity fields" width="400"/>
</p>

Creating an incident is straightforward — provide a title, description, severity level and optional assigned responder. The incident is automatically assigned a "New" status and tracked to the creator.

---

### Incident Timeline
<p align="center">
  <img src="./.github/screenshots/timeline.png" alt="Incident timeline showing status changes and updates" width="400"/>
</p>

A full audit trail is maintained for every incident. Each status change, assignment, and resolution is recorded with the user who made the change and when.

---

### Permission-Based Authorization
<p align="center">
  <strong>Viewer</strong> — Read-only access<br/>
  <img src="./.github/screenshots/viewer-header.png" width="400"/><br/>
  <img src="./.github/screenshots/viewer-incident-details.png" width="400"/><br/><br/>
  &nbsp;&nbsp;
  <strong>Admin</strong> — Full management capabilities<br/>
  <img src="./.github/screenshots/admin-header.png" width="400"/><br/>
  <img src="./.github/screenshots/admin-incident-details.png" width="400"/>
</p>

IncidentHub enforces fine-grained permissions. Viewers can read incidents, responders can update, and admins have full management capabilities.

---

### Real-Time Updates
<p align="center">
  <img src="./.github/screenshots/realtime-demo.gif" alt="Real-time incident updates via SignalR" width="800"/>
</p>

Incident changes are broadcast in real-time to all connected users via SignalR, ensuring the dashboard stays current without manual refreshes.

## 🌐 Live Demo

Available upon request for recruiters and hiring managers.

## 🏗️ Architecture

| Layer | Technology |
|---|---|
| Frontend | React 19 with TypeScript |
| Backend | .NET 10 Minimal API with CQRS pattern |
| Real-time | SignalR |
| Authentication | Auth0 (JWT, RBAC) |
| Database | SQL Server / Azure SQL |
| State Management | TanStack Query (React Query) |
| Hosting | Azure App Service (F1) + Azure Static Web Apps |
| CI/CD | GitHub Actions |

## 📦 Project Structure

```
IncidentHub/
├── IncidentHub.Api/      # .NET 10 Minimal API — CQRS, SignalR, Auth0 JWT validation, EF Core
├── IncidentHub.Test/     # xUnit unit and integration tests
└── IncidentHub.Web/      # React 19 / TypeScript frontend — real-time updates, role-based UI
```

## 🔑 Key Components

### Backend
- MediatR for CQRS implementation
- FluentValidation for request validation
- Entity Framework Core for data access
- Clean architecture with separate features
- Auth0 Management API integration for user retrieval

### Frontend
- Custom UI components (Severity badges, Status indicators)
- Real-time connection status monitoring
- User assignment dropdown with role-based filtering
- Toast notifications for user feedback

## 🔧 Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js 18+](https://nodejs.org)
- SQL Server (e.g. SQL Server Express)
- An [Auth0](https://auth0.com) account (free tier)

> Deploying this project yourself also requires the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) and an Azure subscription — not needed for local development.

### 1. Clone the repository

```bash
git clone https://github.com/apexit13/IncidentHub.git
cd IncidentHub
```

### 2. Configure the API

Copy `IncidentHub.Api/appsettings.Development.template.json` to `IncidentHub.Api/appsettings.Development.json` and fill in your values:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=IncidentHub;Trusted_Connection=true;TrustServerCertificate=true;"
  },
  "Auth0": {
    "Domain": "your-tenant.auth0.com",
    "Audience": "your-api-identifier",
    "ManagementApiClientId": "your-api-explorer-client-id",
    "ManagementApiClientSecret": "your-api-explorer-client-secret"
  },
  "TestUser": {
    "DefaultPermissionSet": "admin"
  }
}
```

This file is gitignored and never committed.

> **ManagementApiClientId / ManagementApiClientSecret** — IncidentHub calls the Auth0 Management API at runtime to retrieve user information for incident assignment. Use the credentials from the **API Explorer Application** that Auth0 creates automatically in every tenant — no custom M2M app needed. Find it under **Applications → API Explorer Application** in the Auth0 Dashboard.

### 3. Set up Auth0

#### Register an API

In the [Auth0 Dashboard](https://manage.auth0.com), go to **APIs → Create API**. Set the identifier (audience) to match `Auth0:Audience` in your config. Add the following permissions:

| Permission | Description |
|---|---|
| `read:incidents` | View incidents |
| `create:incidents` | Create new incidents |
| `manage:incidents` | Update and manage incidents |
| `assign:incidents` | Assign incidents to responders |
| `read:users` | View user information |

Enable **RBAC** and **Add Permissions in the Access Token** in the API settings.

#### Register a SPA Application

Go to **Applications → Create Application** and select **Single Page Application**. Add `http://localhost:5173` to Allowed Callback URLs, Logout URLs, and Web Origins.

#### Create roles and assign permissions

| Role | Permissions |
|---|---|
| `Admin` | `read:incidents`, `create:incidents`, `manage:incidents`, `assign:incidents`, `read:users` |
| `Responder` | `read:incidents`, `manage:incidents`, `read:users` |
| `Viewer` | `read:incidents`, `read:users` |

Assign users to roles via **User Management → Users → Roles**.

#### Configure the Post-Login Action

In the Auth0 Dashboard go to **Actions → Library** and click **Build Custom Action**. Name it (e.g. `IncidentHub Post Login`), select **Login / Post Login** as the trigger, and click **Create**.

Add the `auth0` npm dependency:

| Name | Version |
|---|---|
| `auth0` | `3.7.0` |

Add the following secrets:

| Secret | Value |
|---|---|
| `AUTH0_DOMAIN` | Your Auth0 domain |
| `AUTH0_CLIENT_ID` | Your API Explorer Application Client ID |
| `AUTH0_CLIENT_SECRET` | Your API Explorer Application Client Secret |

Paste in the following code and click **Deploy**:

```typescript
const { ManagementClient } = require('auth0');

exports.onExecutePostLogin = async (event, api) => {
  const namespace = 'https://incidenthub.example.com';
  const roles = event.authorization?.roles ?? [];

  let permissionNames = [];
  try {
    const management = new ManagementClient({
      domain: event.secrets.AUTH0_DOMAIN,
      clientId: event.secrets.AUTH0_CLIENT_ID,
      clientSecret: event.secrets.AUTH0_CLIENT_SECRET,
    });

    const permissions = await management.getUserPermissions({ 
      id: event.user.user_id 
    });

    permissionNames = permissions.map(p => p.permission_name);
  } catch (err) {
    console.error('Failed to get permissions:', String(err));
  }

  // Access token — read by the API
  api.accessToken.setCustomClaim(`${namespace}/roles`, roles);

  // ID token — read by React frontend
  api.idToken.setCustomClaim(`${namespace}/roles`, roles);
  api.idToken.setCustomClaim(`${namespace}/permissions`, permissionNames);
};
```

Go to **Actions → Flows → Login**, drag the **IncidentHub Post Login** action into the flow between **Start** and **Complete**, and click **Apply**.

#### Create test users

Create at least two users in Auth0 and assign them different roles (e.g. one Admin, one Viewer) to test permission-based UI behaviour.


### 4. Configure the frontend

Copy `IncidentHub.Web/.env.local.template` to `IncidentHub.Web/.env.local` and fill in your values:

```dotenv
VITE_API_URL=https://localhost:7125
VITE_AUTH0_DOMAIN=your-tenant.auth0.com
VITE_AUTH0_CLIENT_ID=your-spa-client-id
VITE_AUTH0_AUDIENCE=your-api-identifier
VITE_AUTH0_SCOPE=openid profile email
```

This file is gitignored and never committed.

> `VITE_AUTH0_AUDIENCE` must match the API Identifier set in your Auth0 API registration and the `Auth0:Audience` value in `appsettings.Development.json`. If they don't match, Auth0 will issue a token for the wrong audience and the API will reject it with a 401.

> **Note:** The frontend must run on `http://localhost:5173`. If Vite starts on a different port because 5173 is already in use, Auth0 authentication and API calls will fail. Either free up port 5173 or add the alternative port to your Auth0 Allowed Callback URLs, Logout URLs, Web Origins, and the API CORS policy.

### 5. Run the API

```bash
dotnet run --project IncidentHub.Api
```

The database and schema are created automatically on first run via `MigrateAsync()`. No manual migration step required.

The API will be available at `https://localhost:7125/scalar/v1`.

### 6. Run the frontend

```bash
cd IncidentHub.Web
npm install
npm run dev
```

The app will be available at `http://localhost:5173`.

> **Local dev note:** In `Development` mode the API uses `TestUserMiddleware` instead of Auth0 — no token required. The permission set is controlled via the `X-Permissions` request header:
>
> | Header | Values | Default |
> |---|---|---|
> | `X-Permissions` | `admin`, `responder`, `viewer` | `admin` |
>
> Test endpoints via Scalar at `https://localhost:7125/scalar/v1` by adding the header manually, or use the examples below.

#### PowerShell (Windows):
```powershell
# Admin permissions
(Invoke-WebRequest -Uri "https://localhost:7125/api/incidents" -Headers @{ "X-Permissions" = "admin" } -UseBasicParsing).Content

# Responder permissions
(Invoke-WebRequest -Uri "https://localhost:7125/api/incidents" -Headers @{ "X-Permissions" = "responder" } -UseBasicParsing).Content

# Viewer permissions
(Invoke-WebRequest -Uri "https://localhost:7125/api/incidents" -Headers @{ "X-Permissions" = "viewer" } -UseBasicParsing).Content
```

#### Bash (Mac/Linux/Git Bash):
```bash
# Admin permissions
curl -k https://localhost:7125/api/incidents -H "X-Permissions: admin"

# Responder permissions
curl -k https://localhost:7125/api/incidents -H "X-Permissions: responder"

# Viewer permissions
curl -k https://localhost:7125/api/incidents -H "X-Permissions: viewer"
```
> -k skips SSL certificate verification — safe for local development only

## 🛠️ Development

### Key Commands

```bash
# Backend (with hot reload)
dotnet watch run --project IncidentHub.Api --launch-profile https

# Frontend
cd IncidentHub.Web && npm run dev
```

## 📚 API Documentation

API documentation available via Scalar at `https://localhost:7125/scalar/v1`

## 🧪 Testing

### Test Structure

**Integration Tests**
- `AuthorizationTests` — permission-based access control across roles
- `IncidentEndpointsTests` — API endpoint testing
- `UnauthorizedTests` — unauthenticated and forbidden request handling

**Unit Tests — Commands**
- `CreateIncidentCommandHandlerTests`
- `AssignIncidentCommandHandlerTests`
- `UpdateIncidentStatusCommandHandlerTests`

**Unit Tests — Queries**
- `GetIncidentsQueryHandlerTests`

**Validation Tests**
- `CreateIncidentCommandValidatorTests` — FluentValidation rule enforcement

### Test Architecture

- **xUnit** as the testing framework
- **Moq** for mocking dependencies
- **FluentAssertions** for readable assertions
- **Entity Framework Core In-Memory** for fast database tests
- **TestUserMiddleware** integration for authorization testing

### Running Tests

```bash
# Run all tests
dotnet test IncidentHub.Test

# Run with code coverage
dotnet test IncidentHub.Test --collect:"XPlat Code Coverage"

# Run specific category
dotnet test IncidentHub.Test --filter "Category=Unit"
```
### Test Architecture

- **xUnit** as the testing framework
- **Moq** for mocking dependencies
- **FluentAssertions** for readable assertions
- **Entity Framework Core In-Memory** for fast database tests
- **TestUserMiddleware** integration for authorization testing

### Running Tests

```bash
# Run all tests
dotnet test IncidentHub.Test

# Run with code coverage
dotnet test IncidentHub.Test --collect:"XPlat Code Coverage"

# Run specific category
dotnet test IncidentHub.Test --filter "Category=Unit"
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
