Common Module – Java Web Project (Spring + Hibernate + JSP)
📌 Overview

This project is a Common Module Template created before starting any enterprise-level Java web application.
It includes basic configurations and structure using:

Spring Framework

Hibernate ORM

JSP

Servlet

JDBC

CSS

Bootstrap

Maven

Tomcat Server

This module can be reused as a base structure for any Spring MVC + Hibernate project.

🛠 Technologies Used

Java 8+

Spring MVC

Hibernate ORM

JSP

JSTL

Servlet API

MySQL Database

Maven

Apache Tomcat

HTML5

CSS3

Bootstrap

```
📁 Project Structure
src/main/java
 └── com.xworkz.project
      ├── controller
      ├── service
      ├── service.impl
      ├── repository
      ├── entity
      └── config

src/main/webapp
 ├── WEB-INF
 │    ├── web.xml
 │    ├── spring-servlet.xml
 │    └── views (JSP files)
 ├── css
 └── index.jsp

```

⚙ Configuration Included

✔ DispatcherServlet configuration
✔ Spring Bean configuration
✔ Hibernate configuration (SessionFactory)
✔ DataSource configuration
✔ Transaction management
✔ Basic CRUD setup
✔ JSP View Resolver
✔ Bootstrap UI integration

🗄 Database Configuration

Update your database credentials in:

hibernate.cfg.xml


Example:

<property name="hibernate.connection.url">jdbc:mysql://localhost:3306/your_db</property>
<property name="hibernate.connection.username">root</property>
<property name="hibernate.connection.password">password</property>

🚀 How to Run the Project

Clone the repository

git clone <repository-url>


Import as Maven Project in IDE (Eclipse/IntelliJ)

Configure MySQL Database

Update DB credentials

Run on Apache Tomcat Server

Open browser:

http://localhost:8080/project-name/

🎯 Purpose of This Module

Avoid rewriting configuration for every project

Standardize folder structure

Reusable base template

Clean MVC architecture

Beginner-friendly enterprise setup

👨‍💻 Author

Sannidhi G S
Java Full Stack Developer
