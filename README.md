# 🏥 Healthcare Management System

## 🚀 Live Demo

Try the deployed application:

- [Patient Dashboard](https://healthcare-management-system-lm2i.onrender.com/)
- [Appointments Dashboard](https://healthcare-management-system-lm2i.onrender.com/appointments.html)

> This demo uses temporary storage. Records may reset after a restart. Use fictional patient details only.

## Project Overview

The Healthcare Management System is a web-based application developed using Java Spring Boot and MySQL to simplify and streamline healthcare operations. It provides an organized platform for managing patient information, medical records, appointments, staff details, and billing activities.

The main objective of this project is to improve the efficiency of healthcare management by reducing manual work, maintaining structured patient information, and simplifying administrative processes.

✨ Key Features

- Patient Management: Register patients and maintain their personal and medical information.
- Appointment Management: Schedule and manage appointments, with filters for upcoming and past visits.
- Staff Management: Maintain information about doctors, nurses, and healthcare staff.
- Medical Records: Organize patient medical history and treatment information.
- Inventory Management: Track medicines, medical equipment, and supplies.
- Billing Management: Manage consultation charges, treatment bills, and payment records.

🛠️ Technologies Used

Category| Technology
Programming Language| Java 17
Backend Framework| Spring Boot
Database| MySQL
ORM| Hibernate
Data Access| Spring Data JPA
Build Tool| Maven
API Testing| Postman
IDE| IntelliJ IDEA

📂 Project Structure

Healthcare-Management-System/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/hms/
│       │       ├── controller/
│       │       ├── service/
│       │       ├── model/
│       │       └── repository/
│       │
│       └── resources/
│           └── application.properties
│
└── pom.xml

⚙️ Installation and Setup

1. Clone the repository

git clone https://github.com/vasanthkumarbISE/Healthcare-Management-System.git

2. Open the project

Open the "Healthcare-Management-System-main" folder in IntelliJ IDEA.

3. Configure MySQL

Create a database:

CREATE DATABASE hms_db;

4. Configure application.properties

Update your database credentials:

spring.datasource.url=jdbc:mysql://localhost:3306/hms_db
spring.datasource.username=your_username
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8080

5. Run the application

Run the main Spring Boot application:

"HealthManagementSystemApplication.java"

Alternatively, use Maven:

mvn spring-boot:run

6. Access the application

http://localhost:8080

🧪 API Testing

The REST APIs can be tested using Postman.

Example operations:

- POST – Create patient records.
- GET – Retrieve patient information.
- PUT – Update existing records.
- DELETE – Remove records.

🚀 Future Enhancements

- Implement role-based authentication and authorization.
- Develop a responsive frontend using React.
- Add email and SMS notifications.
- Introduce analytics and reporting features.
- Improve data security and access management.

🎯 Project Objective

To develop an efficient and user-friendly healthcare management solution that simplifies hospital administration, improves patient information management, and supports better healthcare operations.

👨‍💻 Developer

Vasanth Kumar B.

GitHub: https://github.com/vasanthkumarbISE

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
