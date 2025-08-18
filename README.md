# To-Do List API with Java and Spring Boot

## Description

This is a simple RESTful API for managing a to-do list, built with Java and the Spring ecosystem. The application allows for basic CRUD (Create, Read, Update, and Delete) operations for tasks.

Tasks are sorted by priority (from highest to lowest) and then by name (in alphabetical order).

## Technologies Used

* **Language:** Java 17
* **Framework:** Spring Boot 3.5.4
* **Data Persistence:** Spring Data JPA
* **Database:**
    * MySQL (Production Environment)
    * H2 Database (Test Environment)
* **Dependency Manager:** Maven
* **API Documentation:** SpringDoc OpenAPI (Swagger)

## Practices Adopted

* **Layered Architecture:** The project is divided into Controller, Service, and Repository layers to separate responsibilities.
* **RESTful API:** The API follows REST design principles for resource handling.
* **Dependency Injection:** Uses Spring's dependency injection mechanism to manage application components.
* **Data Validation:** API inputs are validated using Spring Validation.
* **Maven Wrapper:** The project includes the Maven Wrapper (`mvnw`), which makes it easy to build and run the project without needing to install Maven manually.

## How to Run

1.  **Prerequisites:**
    * JDK 17 or higher.
    * A running MySQL database server.

2.  **Configuration:**
    * Clone the repository to your local machine.
    * Configure your MySQL database credentials in the `src/main/resources/application.properties` file.

3.  **Execution:**
    * Open a terminal in the project's root folder.
    * Run the following command to start the application:
        ```bash
        ./mvnw spring-boot:run
        ```
    * The application will be available at `http://localhost:8080`.

4.  **API Documentation:**
    * After starting the application, you can access the interactive API documentation (Swagger UI) at the following address:
        `http://localhost:8080/swagger-ui.html`

## API Endpoints

The API exposes the following endpoints on the `/todos` resource.

---

### **POST** `/todos`

Creates a new task. You must send a JSON object in the request body with the fields as expected by the API.

* **Example request body (JSON):**
    ```json
    {
      "nome": "Study Spring Boot",
      "descricao": "Finish the Udemy REST API course",
      "realizado": false,
      "prioridade": 1
    }
    ```

---

### **GET** `/todos`

Lists all registered tasks, sorted by priority and name.

---

### **PUT** `/todos`

Updates an existing task. You must send the complete JSON object, including the `id` of the task you want to modify.

* **Example request body (JSON):**
    ```json
    {
      "id": 1,
      "nome": "Study Spring Boot and Tests",
      "descricao": "Finish the Udemy REST API course and create unit tests.",
      "realizado": false,
      "prioridade": 2
    }
    ```

---

### **DELETE** `/todos/{id}`

Deletes a specific task based on the `id` provided in the URL.

* **Example usage:**
    * To delete the task with `id = 1`, make a `DELETE` request to: `http://localhost:8080/todos/1`
