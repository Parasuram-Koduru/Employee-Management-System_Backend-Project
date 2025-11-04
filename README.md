# 🧾 Employee Management System (Backend)

The **Employee Management System** is a Spring Boot–based backend application designed to manage employees and their project allocations efficiently.  
It provides RESTful APIs for performing CRUD operations on Employees and Projects, along with advanced features like search, pagination, and employee–project mapping.

---

## 🚀 Features
✅ Employee CRUD Operations – Add, update, view, and delete employee records.  
✅ Project Management – Create and assign employees to specific projects.  
✅ Employee–Project Mapping – Many-to-Many relationship using Hibernate and JPA.  
✅ Search & Pagination – Filter employees or projects efficiently.  
✅ Validation & Exception Handling – Robust error responses for invalid data.  
✅ MySQL Database Integration – Uses Spring Data JPA for persistence.  
✅ REST API Endpoints – Fully tested with Postman.  

---

## 🧩 Tech Stack
| Layer               | Technology                    |
|---------------------|-------------------------------|
| **Backend Framework**| Spring Boot                   |
| **ORM**             | Hibernate / JPA               |
| **Database**        | MySQL                         |
| **Language**        | Java                          |
| **Build Tool**      | Maven                         |
| **Testing Tool**    | Postman                       |
| **IDE**             | IntelliJ IDEA / Eclipse       |

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Parasuram-Koduru/Employee-Management-System_Backend-Project.git
````

### 2️⃣ Configure the Database

Open `src/main/resources/application.properties` and update:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_management?createDatabaseIfNotExist=true
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

### 3️⃣ Run the Application

```bash
mvn spring-boot:run
```

### 4️⃣ Test the APIs

Use **Postman** or any API testing tool to test endpoints like:

* `GET  /api/employees`
* `POST /api/employees`
* `PUT  /api/employees/{id}`
* `DELETE /api/employees/{id}`

---

## 📬 API Highlights

| Method | Endpoint                                           | Description                         |
| ------ | -------------------------------------------------- | ----------------------------------- |
| GET    | `/api/employees`                                   | Get all employees (with pagination) |
| GET    | `/api/employees/{id}`                              | Get employee by ID                  |
| POST   | `/api/employees`                                   | Add new employee                    |
| PUT    | `/api/employees/{id}`                              | Update employee                     |
| DELETE | `/api/employees/{id}`                              | Delete employee                     |
| GET    | `/api/projects`                                    | Get all projects                    |
| POST   | `/api/projects`                                    | Add new project                     |
| POST   | `/api/projects/{projectId}/employees/{employeeId}` | Assign employee to project          |

---

## 🧮 Database Schema

**Employee Table**

* id (Primary Key)
* name
* email
* department
* salary

**Project Table**

* id (Primary Key)
* title
* description
* duration

**Employee_Project Table**

* employee_id (FK)
* project_id (FK)

---

## 🧠 Future Enhancements

🔒 Add Role-based Authentication (Spring Security + JWT)
🕒 Add Audit Fields (`createdAt`, `updatedAt`)
💌 Integrate Email Notifications
🌐 Build a Frontend using React.js

---

## 🧑‍💻 Author

**Parasuram Koduru**
💼 Java | Spring Boot | Hibernate | MySQL
📧 kodurushyam1@gmail.com
🌐 https://github.com/Parasuram-Koduru

---

⭐ **If you like this project, don’t forget to give it a star!**
