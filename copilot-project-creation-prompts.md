# GitHub Copilot Prompts for Project Creation & Scaffolding

This document contains comprehensive prompts to help you create new projects from scratch using GitHub Copilot. These prompts are organized by project type and development phase.

## Table of Contents

1. [Initial Project Setup](#initial-project-setup)
2. [Web Development Projects](#web-development-projects)
3. [Backend/API Projects](#backendapi-projects)
4. [Mobile Development](#mobile-development)
5. [Desktop Applications](#desktop-applications)
6. [Data Science & ML Projects](#data-science--ml-projects)
7. [DevOps & Infrastructure](#devops--infrastructure)
8. [Testing & Quality Assurance](#testing--quality-assurance)
9. [Documentation & README](#documentation--readme)

---

## Initial Project Setup

### Basic Project Initialization
```
Create a new project structure for a [PROJECT_TYPE] application called [PROJECT_NAME]. 
Include:
- Package.json/requirements.txt/equivalent
- Basic folder structure
- Git initialization files (.gitignore, README.md)
- Environment configuration files
- Basic configuration files for the tech stack
```

### Environment Setup
```
Set up a development environment for [TECH_STACK] including:
- Development dependencies
- Build tools configuration
- Code formatting (Prettier, ESLint, etc.)
- Pre-commit hooks
- Environment variables template
```

---

## Web Development Projects

### React Application
```
Create a complete React application scaffold with TypeScript including:
- Create React App or Vite setup
- Component folder structure (components, pages, hooks, utils)
- State management setup (Redux/Zustand/Context)
- Routing configuration
- Styling solution (CSS modules/Styled Components/Tailwind)
- API service layer
- Error boundary components
- Testing setup with Jest and React Testing Library
```

### Full-Stack JavaScript
```
Create a full-stack JavaScript application with:
- Frontend: React/Vue/Angular
- Backend: Node.js with Express
- Database: MongoDB/PostgreSQL with ORM/ODM
- Authentication system
- API documentation with Swagger
- Docker configuration
- CI/CD pipeline setup
```

---

## Backend/API Projects

### Node.js REST API
```
Create a Node.js REST API with Express including:
- Project structure (routes, controllers, middleware, models)
- Database integration (MongoDB/PostgreSQL)
- Authentication and authorization (JWT)
- Input validation and sanitization
- Error handling middleware
- Logging system
- API documentation with Swagger/OpenAPI
- Rate limiting and security headers
- Testing with Jest and Supertest
```

### Microservices Architecture
```
Design a microservices architecture including:
- Service discovery
- API Gateway configuration
- Inter-service communication
- Database per service pattern
- Event-driven architecture
- Monitoring and observability
- Docker and Kubernetes configurations
```

---

## Mobile Development

### React Native App
```
Create a React Native application structure including:
- Navigation setup (React Navigation)
- State management (Redux/MobX)
- Native module integration
- Styling and theming
- API integration
- Push notifications setup
- Testing with Detox
- Build configuration for iOS and Android
```

### Native iOS (Swift)
```
Create an iOS application structure with Swift including:
- Storyboard and programmatic UI setup
- MVVM architecture
- Core Data for persistence
- Network layer with URLSession
- Unit and UI testing
- App Store deployment configuration
```

---

## DevOps & Infrastructure

### Infrastructure as Code
```
Create infrastructure setup with [Terraform/CloudFormation/Pulumi] including:
- Modular infrastructure design
- Environment-specific configurations
- Security groups and networking
- Database and storage setup
- CI/CD pipeline infrastructure
- Monitoring and alerting
- Backup and disaster recovery
```

### Kubernetes Deployment
```
Set up Kubernetes deployment configuration including:
- Deployment and service manifests
- ConfigMaps and Secrets
- Ingress controllers
- Persistent volume claims
- Health checks and probes
- Horizontal pod autoscaling
- Helm charts
- Monitoring with Prometheus/Grafana
```

### CI/CD Pipeline
```
Create a comprehensive CI/CD pipeline with [GitHub Actions/GitLab CI/Jenkins] including:
- Build and test automation
- Code quality checks (linting, security scanning)
- Automated testing (unit, integration, e2e)
- Deployment strategies (blue-green, canary)
- Environment management
- Rollback procedures
- Notification systems
```

---

## Testing & Quality Assurance

### Test Automation Framework
```
Set up a comprehensive testing framework including:
- Unit testing setup and configuration
- Integration testing strategy
- End-to-end testing with [Playwright/Cypress/Selenium]
- Performance testing with [k6/JMeter]
- API testing with [Postman/Newman/REST Assured]
- Test data management
- Reporting and analytics
- CI integration
```

### Code Quality Setup
```
Implement code quality tools and practices including:
- Linting configuration (ESLint, Pylint, etc.)
- Code formatting (Prettier, Black, etc.)
- Pre-commit hooks with Husky/pre-commit
- Code coverage reporting
- Static analysis tools (SonarQube, CodeClimate)
- Security scanning (Snyk, OWASP ZAP)
- Documentation generation
```

---

## Documentation & README

### Comprehensive README
```
Create a professional README.md file including:
- Project description and features
- Installation and setup instructions
- Usage examples and API documentation
- Contributing guidelines
- Architecture overview
- Troubleshooting section
- License and acknowledgments
- Badges for build status, coverage, version
```

### API Documentation
```
Generate comprehensive API documentation including:
- OpenAPI/Swagger specification
- Interactive API explorer
- Authentication examples
- Error code reference
- Rate limiting information
- SDK generation
- Postman collection
```

### Technical Documentation
```
Create technical documentation structure including:
- Architecture decision records (ADRs)
- Development setup guide
- Deployment procedures
- Monitoring and alerting guides
- Security guidelines
- Performance optimization tips
- Troubleshooting playbooks
```

---

## Tips for Using These Prompts

1. **Customize the placeholders**: Replace `[PROJECT_TYPE]`, `[PROJECT_NAME]`, `[TECH_STACK]` with your specific requirements
2. **Be specific**: Add more context about your project requirements, target audience, and constraints
3. **Iterate**: Start with basic prompts and then ask for specific improvements or additions
4. **Combine prompts**: Use multiple prompts together for comprehensive project setup
5. **Ask for explanations**: Add "and explain the reasoning behind each choice" to understand the decisions

## Example Usage

Instead of just saying "Create a React app", try:
```
Create a React application scaffold for an e-commerce platform with TypeScript including:
- Product catalog with search and filtering
- Shopping cart functionality
- User authentication
- Payment integration setup
- Admin dashboard
- Responsive design with Tailwind CSS
- State management with Redux Toolkit
- Testing with Jest and React Testing Library
```

This will give you a much more comprehensive and tailored project structure!
