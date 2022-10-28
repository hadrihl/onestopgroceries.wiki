## Assignment 1: 

The objective of this assigment is to develop billing module for the "One Stop Groceries" e-commerce website. Some specification are:

* Enhance the BillingService class so it gets instantiated, and the dependencies shall get
injected

* Write Java Configuration class to instantiate required classes from external library

* Develop Entity, Controller, Service and DAO classes to add store to the system

* Create the Store Entity object with below fields, String name, String phone_number, String[] localities

* Develop a Controller class with a method to add Store to the system with POST HTTP method

* Develop a Service class to add Store to the repository

* Develop a DAO class that just adds given store to the list of stores maintained

## Assignment 2: Spring Boot and Spring Boot + JPA

The objective of this assignment is to apply Spring Boot + JPA. Students are asked to develop Spring Boot application named `LocateMe`, is an platform that provides details of all outlets of OneStopGroceries in user's neighorhood. The application should have a list of stores in the town. 

## Assignment 3: Spring Security, Apply Error Handling and Apply Logging Features

The objective of this assignment is 1) to apply Spring Security; 2) to apply error handling; 3) to apply logging features.

* Create user, role, and user_role tables in the database

* Add entries into user_role tables

* Apply authorization

* Develop 5 unit tests cases to validate the role based authorization logging

* implement the rolling file appender and log at the class level. 

* Create global exception handling that can handle exception. Create an exception class StoreNotFoundException. Create exception handler specific to the controller. Let the service throw StoreNotFoundException if no store is found for given email. Let the StoreNotFoundException handler route to view store page and show the error message in view store page. 