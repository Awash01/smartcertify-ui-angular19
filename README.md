# SmartCertify – Full-Stack Online Course Certification Platform

SmartCertify is a full-stack online course certification platform built using **Angular 19, ASP.NET Core 9 Web API, Microsoft SQL Server, and Microsoft Azure**.

The platform provides an interactive learning environment where users can browse courses, attempt assessments, track their progress, and receive certifications upon successful completion.

The application follows **Clean Architecture** principles to ensure scalability, maintainability, security, and separation of concerns.

## Features

### 1. Course Management
- Browse and explore available courses.
- View course details and related content.
- Start, pause, and resume assessments.
- Complete tests and receive certifications.
- Access video references for additional learning.
- Dynamic course filtering and browsing.

### 2. Frontend – Angular 19
- Angular Standalone Components.
- Component-based application architecture.
- Data binding and built-in directives.
- Lazy loading and routing.
- Angular Signals for reactive state management.
- Computed Signals and Effects.
- Reusable Angular services.
- HTTP Client integration for backend API communication.
- Parent-child component communication using Input() and Output().
- Global HTTP error handling using Interceptors.
- Toast notifications for error messages.

### 3. Backend – ASP.NET Core 9 Web API
- RESTful API development using ASP.NET Core 9.
- Clean Architecture implementation.
- Complete CRUD operations (GET, POST, PUT, DELETE).
- Partial resource updates using PATCH.
- Entity Framework Core for database operations.
- FluentValidation for request validation.
- Database entity scaffolding.
- Structured API responses.
- OpenAPI, Scalar, and NSwag for API documentation.

### 4. Authentication & Authorization
- Secure authentication using Azure AD B2C.
- Angular integration using Microsoft Authentication Library (MSAL).
- JWT-based authentication and authorization.
- Role-based access control.
- Custom JWT claims for user identification and roles.
- Azure Functions integration with Azure AD B2C API Connector.
- Microsoft Graph API integration for retrieving user information.

### 5. Database Management
- Microsoft SQL Server.
- Azure SQL Database integration.
- Entity Framework Core.
- Database tables and relationships.
- Primary Keys and Foreign Keys.
- Database constraints and indexes.
- SQL operations (SELECT, INSERT, UPDATE, DELETE).

### 6. File & Image Management
- Secure image uploads from Angular to the .NET Web API.
- Private image storage using Azure Blob Storage.
- Image URLs stored in the UserProfile database table.
- Secure, time-limited file access using Shared Access Signatures (SAS Tokens).
- User-specific access to private files.

### 7. Background Processing & Notifications
- Background services for automated database tasks.
- Scheduled notification processing.
- Azure Functions with HTTP and Timer triggers.
- Automated email notifications.
- Integration between Azure Functions and database services.
- Function-to-function communication.

### 8. Monitoring & Error Handling
- API monitoring using Azure Application Insights.
- Request tracking and exception monitoring.
- Global exception handling in ASP.NET Core.
- Structured error responses.
- Angular HTTP Interceptors for global API error handling.
- Toast notifications for displaying errors.
- Request ID tracking.
- Alerts for detecting API failures using Azure Application Insights.
- Custom Kusto Queries for monitoring exceptions.

### 9. Cloud & Deployment
- Azure App Service deployment.
- Azure SQL Database integration.
- Azure DevOps CI/CD pipelines.
- Automated deployment of backend and frontend applications.
- Azure Functions deployment.
- Azure Policy for controlling SQL Database pricing tiers.
- Azure Key Vault integration.
- Managed Identity for secure access to Azure resources.
- Service Principal-based deployment authentication.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Angular 19, TypeScript |
| UI Architecture | Standalone Components |
| State Management | Angular Signals |
| Routing | Angular Router, Lazy Loading |
| API Integration | Angular HttpClient |
| Backend | ASP.NET Core 9 Web API, C# |
| Architecture | Clean Architecture |
| ORM | Entity Framework Core |
| Validation | FluentValidation |
| API Documentation | OpenAPI, Scalar, NSwag |
| Database | Microsoft SQL Server, Azure SQL Database |
| Authentication | Azure AD B2C, MSAL |
| Authorization | JWT, Role-Based Access Control |
| Cloud Platform | Microsoft Azure |
| Storage | Azure Blob Storage |
| Serverless Computing | Azure Functions |
| Background Processing | .NET Background Services |
| Monitoring | Azure Application Insights |
| Security | Azure Key Vault, Managed Identity |
| User Management | Microsoft Graph API |
| CI/CD | Azure DevOps |
| Version Control | Git |

## Architecture

The backend follows **Clean Architecture** principles, separating business logic from infrastructure and external dependencies.

The architecture focuses on:

- Separation of concerns.
- Maintainable and modular code.
- Independent business logic.
- Dependency management through abstractions.
- Scalable application development.
- Easier testing and future enhancements.

The frontend follows Angular's component-based architecture, using standalone components, reusable services, routing, and reactive state management through Signals.

## Azure Services Integration

| Azure Service | Purpose |
|---|---|
| Azure App Service | Hosting Angular and .NET applications |
| Azure SQL Database | Relational database management |
| Azure Blob Storage | Secure image and file storage |
| Azure Functions | Serverless event-driven processing |
| Azure Key Vault | Secure secrets management |
| Azure Application Insights | Application monitoring and diagnostics |
| Managed Identity | Secure authentication between Azure services |
| Azure DevOps | CI/CD and deployment automation |
| Azure Policy | Resource and pricing-tier restrictions |

## Project Requirements

### Backend
- .NET 9 SDK
- Visual Studio 2022 or higher
- Microsoft SQL Server or SQL Server Express
- SQL Server Management Studio (SSMS)
- Azure Data Studio

### Frontend
- Node.js
- npm
- Angular CLI 19.0.4

### Cloud & Deployment
- Microsoft Azure account
- Azure DevOps account for CI/CD workflows

## Installation & Setup

The project contains separate backend and frontend applications.

### 1. Clone the Backend Repository

```bash
git clone https://github.com/learnsmartcoding/smartcertify-api-clean-architecture-dotnet9.git
```

Navigate to the backend directory:

```bash
cd smartcertify-api-clean-architecture-dotnet9
```

### 2. Configure Backend

Restore NuGet dependencies:

```bash
dotnet restore
```

Configure the required application settings:

- SQL Server connection string.
- Azure AD B2C configuration.
- Azure Storage connection details.
- Required Azure service credentials.

Never commit passwords, API secrets, or sensitive connection strings to source control.

### 3. Apply Database Migrations

If Entity Framework Core migrations are configured:

```bash
dotnet ef database update
```

### 4. Run the Backend API

```bash
dotnet run
```

Use the API URL and port configured by the application.

### 5. Clone the Frontend Repository

```bash
git clone https://github.com/Awash01/smartcertify-ui-angular19.git
```

Navigate to the frontend directory:

```bash
cd smartcertify-ui-angular19
```

### 6. Install Frontend Dependencies

```bash
npm install
```

### 7. Run the Angular Development Server

```bash
ng serve
```

Open the application in your browser:

```text
http://localhost:4200/
```

The application automatically reloads when source files are modified.

## Build & Testing

### Build Angular Application

```bash
ng build
```

The production build artifacts are generated inside the `dist/` directory.

### Run Unit Tests

```bash
ng test
```

The project uses the Karma test runner as specified in its Angular CLI setup.

### End-to-End Testing

```bash
ng e2e
```

An additional end-to-end testing framework may need to be configured.

## API Documentation

The backend supports API documentation through:

- OpenAPI
- Scalar
- NSwag

These tools help developers explore API endpoints, understand request and response structures, and test API functionality.

## Security

- Authentication and authorization are integrated with Azure AD B2C.
- API access can be controlled using roles and JWT claims.
- Sensitive application settings should be stored securely.
- Private files in Azure Blob Storage can be accessed through time-limited SAS tokens.
- Azure Managed Identity and Key Vault can be used to avoid storing credentials directly in application code.

## Monitoring & Background Services

- Azure Application Insights supports API monitoring, request tracking, and exception diagnostics.
- ASP.NET Core Background Services support recurring background database tasks.
- Azure Functions support event-driven and scheduled processing, including notification workflows.
- Application alerts help identify and respond to API failures.

## Live Demo

[SmartCertify – Online Course Certification Platform](https://smartcertify-web.azurewebsites.net/home)

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new branch for your changes.
3. Implement and test your changes.
4. Submit a pull request with a clear description.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.