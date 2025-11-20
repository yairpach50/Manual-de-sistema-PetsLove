# 📘 SYSTEM DOCUMENTATION

## 1. Project Information

Project Name: Petlove Management System
Student Name:\ Yair Pacheco Brito
Course:\ Desarrollo Web
Semester:\ Octavo
Date:\ 18  nov 2025
Instructor: Jaider Quintero

Short Project Description: 

It's a full-stack web application system designed for the comprehensive management of a veterinary clinic. The application allows users to manage information about owners and their pets, schedule appointments, maintain detailed medical records, manage inventory (medications, vaccines), and process payments.

The system consists of a backend developed in Node.js with Express and Sequelize (connected to MySQL) that exposes a RESTful API, and a single-page application (SPA) frontend developed in Angular that consumes that API.

## 2. System Architecture Overview

### 2.1 Architecture Description

The application follows a decoupled client-server architecture.

Client (Frontend): A single-page application (SPA) built in Angular. It runs in the user's browser and is responsible for all user interface and presentation logic.

Server (Backend): A RESTful API built with Node.js and Express. It handles all business logic, data validation, and database communication.

Database: A relational database engine (MySQL, depending on the request) that interacts with the Sequelize ORM.

Communication between the frontend and backend is done exclusively through HTTP requests (GET, POST, PATCH, DELETE) to the REST API endpoints. Authentication is handled using tokens (implicit due to the use of authMiddleware).

### 2.2 Technologies Used

-   Frontend: 
Framework: Angular
Language: TypeScript
UI Library: PrimeNG
Request Handling: HttpClient (RxJS Observables)

-   Backend:
Environment: Node.js
Framework: Express
ORM: Sequelize
Authentication: Custom Middleware (authMiddleware)

-   Database Engine: MySQL

-   Additional Libraries / Tools: 
Express (for routing and web server)
Sequelize (for database management)

### 2.3 Visual explanation of the system’s operation

```         
+------------------+           +------------------------------+           +----------------+
| Angular Frontend |           |  API REST (Backend)          |           |                |
|  (en navegador)  |  <----->  |  (Node.js / Express)         | <-------> | base de datos  |
|                  |           |                              |           |  (MySQL)       |
+------------------|           | (Controladores + Sequelize)  |           +----------------+
       ^                       +------------------------------+
       |                                 |
       +----------(Peticiones HTTP)------+
         (GET, POST, PATCH, DELETE)
                               
```

## 3. Database Documentation 

### 3.1 Database Description

The database is designed to store all persistent data for the PetCare Management System. It captures the core entities of a veterinary clinic and their relationships. This includes:

Client & Pet Data: owners and pets tables.

Appointments: The central appointments table linking pets, veterinarians, and related activities.

Medical Records: Tables for medical_histories , prescriptions , procedures , laboratories , and vaccine_applications.

Inventory & Staff: medicines , vaccines , and veterinarians.

Billing: payments table linked to appointments.

Junction Tables: prescription_medicines to manage the many-to-many relationship between prescriptions and medicines.

### 3.2 ERD – Entity Relationship Diagram

### 3.3 Logical Model

The logical model is defined by the Sequelize model relationships:

Owner-Pet: An Owner has many Pets. A Pet belongs to one Owner.

Pet-Related Data: A Pet has one MedicalHistory and has many Appointments , Procedures , Laboratory results , and VaccineApplications.

Appointment-Related Data: An Appointment has one Payment and has many VaccineApplications , Prescriptions , and Procedures.

Staff-Appointment: A Veterinarian has many Appointments. An Appointment belongs to one Veterinarian.

Prescription-Medicine (M:N): A Prescription belongs to many Medicines through the PrescriptionMedicine junction table.

Vaccine-Application: A Vaccine has many VaccineApplications.

### 3.4 Physical Model (Tables)

| Table  | Column    |       Type       |    PK/FK    | Description |
|--------|-----------|------------------|-------------|-------------|
| owners |   id      |    INTEGER       |      PK     |             |
            name          STRING
            phone         STRING
            email         STRING  
            status        ENUM("ACTIVE", 
                          "INACTIVE")

  pet       id           INTEGER              PK
            name          STRING
            birth_date    DATE
            type          STRING
            color         STRING
            owner_id      INTEGER
            status        ENUM("ACTIVE", 
                          "INACTIVE")

veterinarian  id          INTEGER              PK
             name         STRING
             speciality   STRING
             phone        STRING
             email        STRING
             status       ENUM("ACTIVE", 
                          "INACTIVE")

appointments  id          INTEGER
             pet_id       INTEGER
        veterinarian_id   INTEGER
             date         DATE
            reason        STRING
            status        ENUM("ACTIVE", 
                          "INACTIVE")

Laboratory    id          INTEGER
            pet_id        INTEGER
            test_name     STRING
            result        STRING
            date          DATE
            status        ENUM("ACTIVE", 
                          "INACTIVE")

MedicalHistory  id           INTEGER
                pet_id       INTEGER
                description  STRING
                date         DATE
                status       ENUM("ACTIVE", 
                             "INACTIVE")
 
Medicine      id             INTEGER
              name           STRING
              description    NUMBER
              stock          INTEGER
              price          DECIMAL(10, 2)
              status         ENUM("ACTIVE", 
                             "INACTIVE")

Payment       id              INTEGER
              appointmet.id   INTEGER
              amount          DECIMAL(10, 2)
              method          ENUM
              date            DATE
              status          ENUM("ACTIVE", 
                              "INACTIVE")

Prescription   id               INTEGER
               appointment_id   INTEGER
               name             STRING
               notes            TEXT

PrescriptionMedicine  id                INTEGER
                      prescription_id   INTEGER
                      medicine_id       INTEGER
                      dosage            STRING
                      duration          STRING
                      instructions      STRING

Procedure      id               INTEGER
               pet_id           INTEGER
               appointment_id   STRING
               name             STRING
               description      STRING
               date             DATE    
               status           ENUM("ACTIVE", 
                                "INACTIVE")

Vaccine        id               INTEGER
               name             STRING
               description      STRING
               manufacturer     STRING
               status           ENUM("ACTIVE", 
                                "INACTIVE")

VaccineApplication   id                INTEGER
                     pet_id            INTEGER
                     vaccine_id        INTEGER
                     appointment_id    INTEGER
                     date              DATE
                     dose              STRING
                     status            ENUM("ACTIVE", 
                                       "INACTIVE")



## 4. Use Cases – CRUD

### 4.1 Use Case: Create [Appointment]

Actor: User (e.g., Receptionist, Veterinarian).

Description: The user schedules a new appointment for a pet with a specific veterinarian.

Preconditions: The user must be authenticated. The pet and veterinarian must exist in the database.

Postconditions: A new record is created in the appointments table with the default status "scheduled".

Main Flow: The user navigates to the "Create Appointment" view.

The system loads and displays dropdown lists of existing pets and veterinarians.

The user selects a pet, a veterinarian, a date, and enters the reason for the appointment.

The user clicks "Save".

The frontend (Angular) calls the AppointmentService, which sends a POST request to /api/appointments with the form data.

The backend (Node.js) receives the request, the AppointmentController processes it, and uses the Appointment model to create the new record.

The system returns a success response (201), the frontend displays a confirmation message and redirects to the appointment list.

### 4.2 Use Case: Read [Appointments]

Actor: User.

Description: The user views the list of all scheduled, completed, or canceled appointments.

Preconditions: The user must be authenticated.

Postconditions: A table or list with appointment data is displayed.

Main Flow:

The user navigates to the "Appointments" section.

The frontend (Angular) calls the AppointmentService, which sends a GET request to /api/appointments.

The backend (AppointmentController.getAllAppointments) queries the database, including the names of the pet and associated veterinarian (include).

The backend returns a JSON object containing the appointment array.

The frontend renders the data in the view.

### 4.3 Use Case: Update [Appointment]

Actor: User.

Description: The user modifies the details of an existing appointment (e.g., changes the date, reason, or status).

Preconditions: The user must be authenticated. The appointment must exist.

Postconditions: The appointment record in the appointments table is updated with the new information.

Main Flow:

The user selects "Edit" on an appointment in the list.

The system redirects to the "Update Appointment" view with the appointment ID.

The frontend sends a GET request to /api/appointments/:id to retrieve the current appointment data.

The form is populated with the existing data.

The user modifies the desired fields and clicks "Update."

The frontend sends a PATCH request to /api/appointments/:id with the updated data.

The backend (AppointmentController.updateAppointment) searches for the appointment by its ID, updates its fields and returns the updated appointment (200 OK).

The frontend displays a success message and redirects to the listing.

### 4.4 Use Case: Delete [Appointment]

Actor: User

Description: The user cancels an existing appointment. This is a logical deletion (state change).

Preconditions: The user must be authenticated. The appointment must exist.

Postconditions: The appointment's status in the appointments table is updated to "canceled".

Main Flow:

The user clicks the "Cancel" button on an appointment in the list.

The frontend sends a PATCH request to the specialized route /api/appointments/:id/cancel.

The backend (AppointmentController.cancelAppointment) retrieves the appointment by its ID.

The controller updates the status field to "canceled".

The backend returns a success message (200 OK).

The frontend updates the view to reflect the state change.

## 5. Backend Documentation

### 5.1 Backend Architecture

The backend is implemented with a layered architecture (similar to MVC) on Node.js and Express:

Routes: Define the API endpoints (e.g., /api/appointments). They bind HTTP routes and methods (GET, POST, etc.) to specific controller functions. They also implement middleware, such as authMiddleware, to secure routes.

Controllers: Contain the business logic. They receive requests (req) and return responses (res). They orchestrate the retrieval or modification of data by interacting with the models (e.g., AppointmentController).

Models: Define the data structure, validations, and relationships between tables using Sequelize. They are the only layer that interacts directly with the database (e.g., Appointment.findAll(), Appointment.create()).

Middleware: Functions that run before the controller, mainly used for authentication (authMiddleware) and error handling.

### 5.2 Folder Structure

backend/
├── node_modules/             # Dependencias instaladas del proyecto
├── src/                      # Código fuente principal
│   ├── config/               # Configuraciones del entorno o globales
│   ├── controllers/          # Lógica de negocio y control de respuestas
│   │   ├── Appointment.controller.ts
│   │   ├── Pet.controller.ts
│   │   ├── Owner.controller.ts
│   │   └── ... (demás controladores)
│   ├── database/             # Configuración de la conexión a MySQL
│   │   └── db_pets.ts
│   ├── http/                 # Utilidades para peticiones HTTP 
│   ├── middleware/           # Validaciones previas a los controladores
│   │   └── auth.ts           # Middleware de autenticación
│   ├── models/               # Definición de tablas y relaciones (Sequelize)
│   │   ├── Appointment.ts
│   │   ├── Pet.ts
│   │   ├── Owner.ts
│   │   └── ... (demás modelos)
│   ├── routes/               # Definición de endpoints de la API
│   │   ├── Appointment.routes.ts
│   │   ├── Pet.routes.ts
│   │   └── ... (demás rutas)
│   └── server.ts             # Punto de entrada de la aplicación (Entry Point)
├── .env                      # Variables de entorno (Credenciales BD, Puertos)
├── .gitignore                # Archivos excluidos del control de versiones
├── package.json              # Scripts de ejecución y lista de dependencias
├── package-lock.json         # Árbol de versiones exactas de dependencias
└── tsconfig.json             # Configuración del compilador de TypeScript

### 5.3 API Documentation (REST)

Method Path: `GET /api/appointments`

Purpose:\
Request Body Example: To obtain a list of all appointments.

``` json
 {
    "id": 6,
    "pet_id": 9,
    "veterinarian_id": 1,
    "date": "2025-12-01T15:00:00.000Z",
    "reason": "pruebaa",
    "status": "completado",
    "mascota": {
      "id": 9,
      "name": "Tobby"
    },
    "veterinario": {
      "id": 1,
      "name": "Dr. Juan Pérez "
    }
```

Responses: 
200 OK: Returns an array of appointment objects.
500 Internal Server Error: If a database error occurs.

Method Path: POST /api/appointments

Purpose: Create a new appointment.

Request Body Example:

{
"pet_id": 1,
"veterinarian_id": 2,

"date": "2025-12-01T10:00:00Z",
"reason": "Annual vaccination",
"status": "scheduled"
}
Responses:

201 Created: Returns the newly created appointment.

400 Bad Request: If required data is missing or there is a validation error.


Method Path: GET /api/appointments/:id

Purpose: Get the details of a specific appointment by its ID.

Request Body Example: 
{
  "id": 7,
  "pet_id": 3,
  "veterinarian_id": 1,
  "date": "2025-11-30T10:00:00.000Z",
  "reason": "Consulta general",
  "status": "programado"
}

Responses:

200 OK: Returns the appointment.

404 Not Found: If the appointment cannot be found.


Method Path: PATCH /api/appointments/:id

Purpose: Update the data for a specific appointment.

Request Body Example: (Fields to update)

{
"date": "2025-12-02T11:00:00Z",
"status": "completed"
}

Responses:

200 OK: Returns the updated appointment object.

404 Not Found: If the appointment is not found.

400 Bad Request: Validation error.

Method Path: DELETE /api/appointments/:id

Purpose: Physically delete an appointment from the database.

Responses:

200 OK: Returns a confirmation message.

404 Not Found: If the appointment is not found.

Method Path: PATCH /api/appointments/:id/cancel

Purpose: To logically delete (cancel) an appointment.

Request Body Example: (None)

Responses:

200 OK: Returns a confirmation message.

404 Not Found: If the appointment cannot be found.

### 5.4 REST Client

The API can be tested using REST client tools such as Postman or Insomnia. For protected endpoints, it is first necessary to obtain a token and send it in the request header as a Bearer Token:

Authorization: Bearer <JWT_TOKEN_HERE>

## 6. Frontend Documentation

### 6.1 Technical Frontend Documentation

Framework Used: Angular.
Folder Structure: 

```         
frontend/
└── src/
    └── app/
        ├── components/
        │   ├── appointment/          
        │   │   ├── createappointment/
        │   │   ├── getallappointment/
        │   │   └── updateappointment/
        │   ├── auth/                 
        │   │   ├── login/
        │   │   └── register/
        │   ├── layout/
        │   ├── laboratories/         
        │   ├── medicalhistory/       
        │   ├── medicine/             
        │   ├── owners/               
        │   ├── payment/              
        │   ├── pet/                  
        │   ├── prescription/         
        │   ├── procedure/            
        │   ├── vaccine/              
        │   ├── vaccineapplication/   
        │   └── veterinarian/         
        ├── guards/
        │   └── authguard.ts          
        ├── models/
        │   ├── appointment.model.ts  
        │   ├── auth.model.ts         
        │   └── ... (etc.)
        ├── services/
        │   ├── appointment.service.ts
        │   ├── auth.service.ts       
        │   └── ... (etc.)
        ├── app.config.ts 
        ├── app.html   
        ├── app.routes.ts             
        └── ...

```

Models, services and Components

Models: TypeScript interfaces (e.g., AppointmentI, PetI) are used to define the structure of the data handled by the frontend and received from the API.

Services: These centralize the communication logic with the API. Each backend entity has its own Angular service (e.g., AppointmentService, PetService, AuthService). These services use HttpClient and are responsible for adding authentication headers to requests.

Components: The project is structured in components. For each module (e.g., Appointments, Pets), there are components for Listing (getall...), Creating (create...), and Updating (update...). Angular's ReactiveFormsModule is used for form management and validation.

Guards: An AuthGuard is used to protect the routes. This guard checks if the user is logged in (using AuthService.isLoggedIn()); if not, it redirects them to the /login page. All main CRUD routes are protected by this guard.

### 6.2 Visual explanation of the system’s operation

## 7. Frontend–Backend Integration

The integration between the Angular client and the Node.js server is the core of the application and follows a standard RESTful flow:

Request (Frontend): An Angular component (e.g., CreateAppointmentComponent) captures user input through a reactive form. Upon submission, it calls a method in its corresponding service (e.g., appointmentService.createAppointment(formData)).

Service (Frontend): The AppointmentService constructs the HTTP request. It obtains the authentication token from the AuthService and appends it to the Authorization header. Then, it sends the request (e.g., POST /api/appointments) using HttpClient.

Routing (Backend): The Express API receives the request. The /api/appointments route passes the request through the authMiddleware to verify the token.

Controller (Backend): If authentication is successful, the route invokes the controller method (e.g., AppointmentController.createAppointment).

Logic and Model (Backend): The controller validates the data in `req.body` and uses the Sequelize model (e.g., `Appointment.create(...)`) to save the data to the MySQL database.

Response (Backend): The controller sends a JSON response to the client (e.g., `res.status(201).json(newAppointment)`).

Response Handling (Frontend): The Angular service receives the response within an Observable. The component, which was subscribed (`.subscribe()`) to this response, reacts: it displays a success message to the user and/or redirects to another view (e.g., `router.navigate(['/appointments'])`).

## 8. Conclusions & Recommendations

Conclusions:

The "PetCare Management System" project is a functional and well-structured full-stack application that meets the basic requirements for managing a veterinary clinic. The clear separation between the frontend (Angular) and backend (Node.js/Express) is a modern practice that facilitates maintenance and scalability.

The use of an ORM like Sequelize simplifies database interaction and the definition of complex relationships. The frontend demonstrates robust form handling, routing, and client-side security through guards. The implementation of logical deletion (e.g., deactivatePet, cancelAppointment) is a best practice for maintaining data integrity.

Recommendations:

Pagination: The getAll... endpoints (e.g., getAllAppointments) return all records. This can become slow with large amounts of data. It is recommended to implement pagination (with limit and offset in Sequelize) on the backend and pagination controls on the frontend.

Error Handling: Improve backend error messages so that the frontend can give more specific feedback to the user (e.g., "The email already exists" instead of a generic "400 Bad Request").

## 9. Annexes (Optional)
