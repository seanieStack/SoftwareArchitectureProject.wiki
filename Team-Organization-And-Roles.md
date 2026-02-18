# Team Organization And Roles

## Mark Callan (22363246) - Project Lead & DevOps
### Responsibilities
* Project Planning
* Git workflow management
* API Gateway configuration
* Enviroment configuration
* Deployments (front and backend)
* CI/CD
* Docker configuration (if implemented)
* Swagger / OpenAPI setup
* Documentation mangagement

### Contributions
* 
* 
* 

## Seanie Stack (22374302) - Backend Core Service Developer
### Responsibilities
* Design and implement core mircoservice
* Define and implement
  * Entities
  * DTOs
  * Validation Rules
* Design RESTful API endpoints
* Implement layed architechture
  * Controller
  * Service
  * Repository
* Implement authentication & authorization
* Configure spring security
* Implement role-based access control
* Configure CORS
* Follow HTTP standards
* Work with backend developer 2 to design the database schema

### Contributions
* Github Creation
* Wiki Creation
* Frontend intal creation
* Core service creation
* Support service creation
* API Gateway creation

## Leonardo Ilascu (22353046) - Backend Support Service Developer
### Responsibilities
* Design and implement support mircoservice
* Implement business logic workflows
* Handle cross service communication
  * REST-based sychronous calls
  * Asynchronous messaging for notifaction via message broker
* Follow HTTP standards
* Work with backend developer 1 to design the database schema

### Contributions
* 
* 
* 

## Adam Herron (22362029) & Jason Cushen (22342516) - Front-End Leads
### Responsibilities
* Architecture
  * Folder structure
  * Reusable Components
  * Layout and design (Navbar, sidebar, footer, etc.)
* Authentication
  * Protected routes
  * Role-based routes
  * Token storage
  * Axios interceptions
* API Intergration
  * Redux Toolkit slices
  * Async thunks
  * extraReduces
  * Loading / success / error states
* Features Implementaion
  * Book borrowing + filtering
  * Search features
  * Borrow / Return UI
  * Admin (librarian) dashboard
  * Form validation

### Contributions
* 
* 
* 

##Ugochukwu Egbokwu (22359974) — Backend Integration & Database Engineer
###Responsibilities
*Message Broker & Async Communication
*Configure and set up Message Broker (RabbitMQ/Kafka)
*Implement publish/subscribe pattern between Borrowing Service and Notification Service
*Handle asynchronous event flow (e.g. borrow-created, book-overdue events)

###Database Design & Management
*Design the full database schema for both Core DB and Support DB (PostgreSQL)
*Define all JPA entity relationships (One-to-Many, Many-to-Many)
​*Implement proper entity mappings across both services
*Work with Seanie (Core) and Leonardo (Support) to align schemas across services
*Database indexing and query optimisation for search/filter features
###Error Handling & Data Integrity
*Implement global exception handling (@ControllerAdvice) for standardised JSON error responses
​*Bean Validation on DTOs (@NotNull, @Size, @Email) across services

###Why This Works Well
The database role spans both services — you become the person both backend developers rely on for schema decisions, which gives you natural involvement across the whole backend
Message Broker is a standalone, well-scoped piece that's clearly unowned right now
Both are explicitly required by the assignment spec, so your contributions are directly assessable by the lecturer

## Shared Responsibilities
* Code reviews
* Writing documentation in Wiki
* Proper git usage (branches, PRs, commit messages)
* Testing features as implemented

