# StudentInfo API – LearningRESTAPIs

This is a Spring Boot project that provides RESTful APIs for managing student information.  
It is built with **Spring Boot**, **Spring Web**, and **Maven**.

---

## 🚀 Features
- Create, read, update, and delete (CRUD) student records
- RESTful API endpoints
- Organized controller, service, and repository layers
- Configurable via `application.properties`
- Easy to extend for additional entities

---

## 🛠️ Tech Stack
- **Java 17+**  
- **Spring Boot 3.x**  
- **Maven** (project build tool)  
- **H2 / MySQL** (configurable database)  

---

## 📂 Project Structure
LearningRESTAPIs/
├── src/main/java/com/spring/restapi/LearningRESTAPIs
│ ├── controller/ # REST controllers
│ ├── service/ # Business logic
│ ├── repository/ # Data access layer
│ └── LearningRestapIsApplication.java
├── src/main/resources
│ ├── application.properties
└── pom.xml


---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/12345radha/StudentInfo_API.git
   cd StudentInfo_API/LearningRESTAPIs
2. **Build the project**
      mvn clean install
3. **mvn spring-boot:run**
      mvn spring-boot:run
4. **Access the API**
    Default port: http://localhost:8080
