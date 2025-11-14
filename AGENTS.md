# AGENTS.md - Project Development Log

## Overview
This document tracks significant changes, features, and improvements to the BhraJoe repository. The project appears to be a hybrid Android/Django/React development environment with educational Python materials.

---

## Initial Repository Setup (July 15, 2025)

### Project Structure Established
- **MoviePlus** Android project initialized with Gradle build system
- Configured Google services integration via plugins
- Set up standard Android project structure with dependency management

### Technology Stack
- **Android**: Gradle-based build system with Google Services
- **Django**: Backend framework with comprehensive authentication and API setup
- **React**: Frontend integration with Django backend
- **Python**: Educational materials included for learning purposes

### Django & React Integration
Comprehensive Django-React setup documentation added:

#### Django Backend Features
- **Authentication System**
  - Custom user authentication with username and email options
  - Session management and "remember me" functionality
  - Email verification workflows
  - Token expiration checking mechanisms
  
- **API Development**
  - RESTful API setup with Django REST Framework
  - CORS (Cross-Origin Resource Sharing) configuration for React integration
  - ASGI (Asynchronous Server Gateway Interface) setup for async operations
  
- **E-commerce Features**
  - Shopping cart implementation with add/update/delete functionality
  - Product management system
  
- **Email Services**
  - Email configuration for Django
  - Email verification system
  - Notification capabilities

#### React Frontend Features
- **API Integration**
  - Axios setup for HTTP requests to Django backend
  - Script integration patterns for Django-React communication
  - CORS handling on the frontend
  
- **Development Setup**
  - React-Django integration patterns
  - Environment configuration examples
  - API endpoint consumption patterns

### Deployment & Hosting
- Django API hosting documentation
- GitHub deployment workflows
- Cloud hosting reference materials

### Python Learning Materials
- **Intro to Python Part 1**: Foundational Python concepts (PDF, 826KB)
- **Intro to Python Part 2**: Advanced Python topics (PDF, 610KB)
- **Operators**: Basic arithmetic operators reference
  - Addition, subtraction, multiplication, division, modulo
  - Variable increment patterns

### Development Environment
- Gradle wrapper scripts (Unix & Windows)
- Local properties configuration
- Standard Android .gitignore patterns
- Build configuration for multi-module projects

---

## Project Purpose
This repository serves as:
1. **Android Development**: MoviePlus application with Firebase integration
2. **Full-Stack Web Development**: Django backend with React frontend
3. **Educational Resource**: Python learning materials and code examples
4. **Reference Library**: Comprehensive setup guides and integration patterns

---

## Documentation Structure

### Django References (`/dj/DjangoAndReactSetup-main/DjangoRef/`)
- `Django Setup.txt` - Complete Django initialization guide
- `AuthSetupDjango.txt` - Authentication configuration
- `Customizing Auth.txt` - Custom authentication implementations
- `Customizing Auth with Username.txt` - Username-based auth
- `django-use-email-as-username.txt` - Email as primary identifier
- `django-auth-remember.txt` - Persistent session management
- `EmailVerification.txt` - Email verification flows
- `ExpiredChecking.txt` - Token/session expiration handling
- `MailDjango.txt` - Email service configuration
- `AddCart.txt` - Shopping cart implementation
- `DjangoSQLQuery.txt` - Database query examples

### React References (`/dj/DjangoAndReactSetup-main/ReactDjangoRef/`)
- `AxioReactSetup.txt` - Axios HTTP client configuration
- `AddScript.txt` - Basic script integration
- `AddScriptWithAxio.txt` - Advanced Axios integration patterns
- `Cross-Origin Resource Sharing (CORS).txt` - CORS configuration

### Hosting References (`/dj/DjangoAndReactSetup-main/`)
- `HostingDjangoAPI.txt` - API deployment guide
- `Push to GitHub.txt` - Version control workflows
- Archive files for quick deployment setups

---

## Technical Details

### Android Project (MoviePlus)
- Root project name: `MoviePlus`
- Build system: Gradle 
- Plugins: Android Application, Google Services (Firebase)
- Repository sources: Google Maven, Maven Central, Gradle Plugin Portal
- Module structure: Single app module

### Build Configuration
- Dependency resolution: Strict project-only mode
- Plugin management: Centralized through version catalogs
- Android package filtering: Google and AndroidX namespaces

---

## Notes
- Repository includes both mobile (Android) and web (Django/React) components
- Extensive documentation suggests this is a learning/reference repository
- Setup guides cover authentication, deployment, and integration patterns
- Python materials indicate educational purpose alongside development work

---

## Future Considerations
- Add specific version numbers for dependencies
- Document API endpoints and their purposes
- Create separate documentation for MoviePlus Android app features
- Consolidate Django/React setup into a unified guide
- Add testing strategies and CI/CD pipelines

---

**Last Updated**: November 14, 2025  
**Generated from commits**: Initial repository setup (a52442b)
