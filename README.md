# Sample Time App (Flask + Docker + Kubernetes)

This project is a simple Python Flask application that returns the current time when the `/time` endpoint is accessed.  
The application is containerized using Docker and deployed to Kubernetes (Minikube).

---

## Application Endpoints

- `/` → Returns a basic “Hello world!” message  
- `/time` → Returns the current UTC time in the format:

