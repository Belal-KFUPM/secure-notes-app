# secure-notes-app

# About the Project:

A backend-first Secure Notes / Tasks Web API.

In plain terms:

- It’s a Flask backend application
- It exposes REST API endpoints
- Users can register, log in, and access their own data
- The system is built with security as a first-class concern

What it includes:

- User authentication with hashed passwords
- JWT-based login and protected routes
- Role-based access (basic: user/admin)
- Secure database access (SQL, no injections)
- Logging for important events (logins, failures)
- Dockerized setup so it can be run anywhere
- CI/CD checks (tests, linting, dependency scanning)
