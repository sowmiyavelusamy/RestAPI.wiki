**TACO LOCO**

Web service to calculate order totals for taco Loco

Language used: Java

Web Services: Rest API

Framework: SpringBoot

Code structure:

package: com.springboot.rest
TacoLocoRestApiApplication.java: This is starting main class which has main method. It starts tomcat server.  It locates the controller class with the help of @RestController annotation

package: com.springboot.rest.controller
TacoLocoController.java: This class takes the user input (items & quantities ordered) from the postman return the result to user in JSON format.

package: com.springboot.rest.model
TacoLocoModel.java: This class is nothing but a Pojo class. 

ErrorHandling: Created a customized error handling to throw exception wherever necessary.
