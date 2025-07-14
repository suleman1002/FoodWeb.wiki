 🍕 Food Delivery Web Application

A dynamic and visually appealing food delivery web app built using Java, JSP, Servlets, and JDBC. Users can explore restaurants, view menus, and place orders, while the backend ensures efficient data handling and response.


 🚀 Features

- 🏬 Restaurant cards with cuisine, delivery time, and ratings
- 📋 View menu and ordering functionality
- 🔐 User login & authentication (if implemented)
- 📦 WAR file ready for deployment
- 📁 MVC architecture using DAO pattern

🛠️ Technologies Used

1. Java - Backend logic and Servlet handling
2. JSP - Dynamic webpage rendering
3. JDBC - Database connection
4. HTML/CSS & Bootstrap - Frontend design
5. MySQL - Database management
6. WAR file - For deployment on servers like Apache Tomcat


🔧 How to Run

1. Import the project into Eclipse/IntelliJ as a Dynamic Web Project.
2. Set up your database and update connection parameters in DAO classes.
3. Deploy the `Food_App.war` file on Tomcat server.
4. Visit `http://localhost:8080/Food_App/


🗃️ Database Setup

The project uses MySQL as the backend database. A SQL dump file is provided for quick setup.

📌 Steps to Import Database

1. Open phpMyAdmin or MySQL Workbench.

2. Create a new database (e.g.,'food_app').

3. Import the file:

    File: 'food_app_database.sql'

4. Make sure the database connection string in your code (usually in DAO classes) matches your credentials:

   String url = "jdbc:mysql://localhost:3306/food_app";
   String username = "Your_UserName";
   String password = "Your_Password";
