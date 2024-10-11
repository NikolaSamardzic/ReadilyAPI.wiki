> **Installation Instructions**: For detailed installation instructions, please refer to the [README](https://github.com/NikolaSamardzic/ReadilyAPI) file.

### Project Overview

This project provides a comprehensive API for an online bookstore platform, allowing writers to publish their books and customers to easily browse, search, and purchase them. The API is designed to be efficient, scalable, and secure, facilitating the following key operations:

#### Key Features:

- **Dynamic Book Listings:** Enables real-time browsing and searching of available books.
- **User Management:** Supports user registration and authentication with email verification.
- **Secure Access:** Passwords are securely hashed and salted, ensuring data protection.
- **Role-Based Access Control:** Different endpoints are available depending on the user’s role (admin, writer, customer).
- **API Pagination and Search:** Allows users to filter, search, and paginate through results.
- **Message System:** Enables users to send feedback or questions to the admins via API.
- **Admin Controls:** Provides API endpoints for admins to manage books, users, and system settings.
#### Technology Stack Overview

This project is built using modern web technologies to provide a robust, scalable API:

- **ASP.NET Core**
- **Entity Framework Core**
- **Clean Architecture:** Ensures the system is designed in a modular and maintainable way, keeping core logic independent of external dependencies like the database, allowing for easier testing and adaptability.
- **CQRS (Command Query Responsibility Segregation):** Implemented to separate read (query) and write (command) operations, improving scalability and maintainability by handling them through different models.

#### Key Packages Used:

- **BCrypt**: Used for hashing and salting passwords to ensure that user credentials are securely stored.
- **FluentValidation**: Provides an elegant way to handle validation for request models, ensuring data consistency and integrity throughout the API.
- **Newtonsoft.Json**: Handles JSON serialization and deserialization, making it easier to format and process complex JSON data structures.
- **SixLabors.ImageSharp**: Enables efficient image processing, allowing the system to handle book cover uploads and manipulations.
- **JwtBearer**: Supports JWT-based authentication for secure access to the API, ensuring that only authenticated users can access protected resources.
- **Swashbuckle**: Powers the API's Swagger documentation, automatically generating interactive API documentation to help users and developers explore available endpoints.
- **AutoMapper**: Facilitates smooth mapping between different object models, enhancing productivity by reducing manual mapping code.
#### Security Highlights

The API implements several robust security features to ensure data protection and controlled access:

- **JWT Authentication**: The API uses JSON Web Tokens (JWT) for authentication, ensuring that only authenticated users can access protected resources. JWT tokens are issued upon successful login and are required for accessing most API endpoints.

- **Role-Based Authorization**: A granular role-based authorization system is in place, allowing for fine-tuned access control. Each use case is assigned a specific permission, which can be added or removed at both the user and group levels. This allows for highly flexible security management, ensuring that users only have access to the features and data they are authorized to interact with.

#### Default User Credentials (After Database Initialization)

After the initial setup and database seeding, the following user accounts will be available for testing purposes:

| Role         | Username       | Password     |
| ------------ | -------------- | ------------ |
| **Admin**    | Admin          | Password.123 |
| **Writer**   | AgathaChristie | Password.123 |
| **Customer** | Customer       | Password.123 |
