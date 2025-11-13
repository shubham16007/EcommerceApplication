# E-Commerce-Application

## Project Overview :-

- This backend application manages the E-Commerce Order Processing System, allowing customers to place orders, track order status, and view order details via a RESTful API. Admin users can access complete order information, including fields restricted from regular users.

- The system is built using Java and Spring Boot, focusing on scalability, maintainability, and efficient order handling. The backend uses Spring Data JPA to manage and persist entities such as orders and items. DTOs are used to separate user and admin views, ensuring secure and clear API responses.

# Features

## Customer/User:-

- Place an order with multiple items.

- Retrieve order details (user view, restricted fields hidden).

- List all orders, optionally filtered by status.

- Cancel an order (only if the order is in PENDING status).

## Admin:-


-Retrieve complete order details, including admin-only fields (orderDetails).

-Track order statuses for all users.

-Background scheduler automatically moves PENDING orders to PROCESSING every 5 minutes

## General:-

- Status flow management: PENDING → PROCESSING → SHIPPED → DELIVERED.

- Structured API responses using DTOs.

- Logging of critical actions for monitoring and debugging.


# Technologies:
- Java 17 or above
- Spring Boot 3.0
- Maven
- MySQL
- Spring Data JPA
- MapStruct (for DTO mapping)
- JUnit 5 + Mockito (unit and integration testing)

# API documentation

- base url : localhost:8080/api/orders
Base URL: localhost:8080/api/orders

- /api/orders/create	    POST -	OrderEntity JSON (customerName, items)	 - OrderUserDTO (201 Created)	                            Place a new order
- /api/orders/{id}	        GET	 -											 -	OrderUserDTO (200 OK)	                       Get order details for user view
- /api/orders/admin/{id}	GET	 -											 -	OrderAdminDTO (200 OK)	                       Get full order details for admin
- /api/orders	            GET	 -											 -   List of OrderUserDTO	  					List all orders, optional status filter
- /api/orders/{id}/status	PUT	 - status=PROCESSING | SHIPPED | DELIVERED	 -	OrderUserDTO (200 OK)							    Update order status
- /api/orders/{id}	      DELETE - 											 -	Message string (200 OK)						Cancel an order (only PENDING orders)
- /api/orders/items	        GET	 -											 - List of ItemEntity (200 OK)					   List all items across orders


## Sample Request for Creating an Order

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

POST /api/orders/create
--------------------------------------------

Request Body:
{
  "customerName": "Alice",
  "items": [
    { "name": "Keyboard", "price": 45.0, "quantity": 1 },
    { "name": "Mouse", "price": 25.0, "quantity": 2 }
  ]
}

Response (201 Created):
--------------------------------------------
{
  "id": 101,
  "customerName": "Alice",
  "status": "PENDING",
  "createdAt": "2025-11-13T11:34:35.44982",
  "items": [
    { "name": "Keyboard", "price": 45.0, "quantity": 1 },
    { "name": "Mouse", "price": 25.0, "quantity": 2 }
  ]
}

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Sample Request for Getting Order (User View)
--------------------------------------------

- GET /api/orders/{id}

Path Parameter:
id = 101

Response (200 OK):
{
  "id": 101,
  "customerName": "Alice",
  "status": "PENDING",
  "createdAt": "2025-11-13T11:34:35.44982",
  "items": [
    { "name": "Keyboard", "price": 45.0, "quantity": 1 },
    { "name": "Mouse", "price": 25.0, "quantity": 2 }
  ]
}


Sample Request for Getting Order (Admin View)
---------------------------------------------

- GET /api/orders/admin/{id}

Path Parameter:
id = 101

Response (200 OK):
{
  "id": 101,
  "customerName": "Alice",
  "status": "PENDING",
  "createdAt": "2025-11-13T11:34:35.44982",
  "orderDetails": "Sample order details",
  "items": [
    { "name": "Keyboard", "price": 45.0, "quantity": 1 },
    { "name": "Mouse", "price": 25.0, "quantity": 2 }
  ]
}

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Scheduling

- A scheduled job runs every 5 minutes to automatically move orders from PENDING → PROCESSING, ensuring timely order processing.

# Logging

- All major actions (order creation, status updates, cancellations) are logged using SLF4J.

- Debug-level logs help track item linking and background scheduler activity.

# Testing

- Unit Tests: Using JUnit 5 and Mockito, covering service and controller layers.

- Integration Tests: Using Spring Boot Test and MockMvc for endpoint verification.

# Getting Started

- Clone the repository:

	git clone <your-repo-url>


- Import into IDE (e.g., IntelliJ, Eclipse) as a Maven project.

- Configure your database in application.properties:

	spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
	spring.datasource.username=root
	spring.datasource.password=root
	spring.jpa.hibernate.ddl-auto=update


- Run the application:

	mvn spring-boot:run


- Access APIs via Postman or any HTTP client.

