# Library Management System (Java Swing + MySQL)

Desktop library management application built for a Database Systems / Software Engineering course project (team project, 2023).

## Features

- **Two roles:** admin (librarian) and user/student login and home screens.
- **Catalogue:** add, update and view books with floor/shelf location, category, edition, price and ISBN.
- **Circulation:** rent and return books, loans, payments and password changes.
- **Relational schema:** `books`, `customers`, `librarians`, `floors`, `shelves`, `loans`, `student` with foreign keys between books → floors/shelves.

## Project structure

```
net/javaguides/swing/                 Java Swing screens and JDBC logic
library_project_self_contained.sql    MySQL schema (tables + constraints)
```

## Run

1. Create the database and import the schema:
   ```sql
   CREATE DATABASE library_project;
   USE library_project;
   SOURCE library_project_self_contained.sql;
   ```
2. Download [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) and add the `.jar` to the classpath.
3. Edit the JDBC URL/user in the Java files if needed; the password is read from the `MYSQL_PASSWORD` environment variable (default placeholder `YOUR_PASSWORD`).
4. Compile and start from the login screen:
   ```bash
   javac -cp "mysql-connector-j-8.x.jar" net/javaguides/swing/*.java
   java -cp ".;mysql-connector-j-8.x.jar" net.javaguides.swing.UserLogin
   ```

> Team project: the schema and UI screens were shared work; this repository is a cleaned copy for portfolio purposes.
