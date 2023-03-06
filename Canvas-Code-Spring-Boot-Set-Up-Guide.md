# Steps to set up the Spring Boot application
1. Clone the repo for [Canvas Code Grader](https://github.com/Canvas-Code-Capstone/Canvas-Code). 
     1. All dependencies should automatically load with the maven file. 
2. You have two options for starting up the Spring Boot app, either with the maven tab in your IDE or through the terminal. 
## Maven Tab Steps
1. On the side of your IDE (in this example, the upper right hand side) you should see a _maven_ tab like so. Click on it.

![image](https://user-images.githubusercontent.com/32443614/223279966-5a813c1f-5355-4114-8041-72d04268cf15.png)

2. A window will popup. Navigate to `chromeApiServer > spring-boot > spring-boot:run`.

![image](https://user-images.githubusercontent.com/32443614/223280189-ffc0c185-038e-40d9-baa1-9d5289208329.png)

3. The `Run` terminal should pop open and you will see the program starting up. The screen should look like this

![image](https://user-images.githubusercontent.com/32443614/223282305-64f59480-fa0f-4227-8f33-437a039ede55.png)

4. The Spring Boot app is now running.

## Maven Terminal Steps
Note: for this path to work, you will need to install maven from https://maven.apache.org/download.cgi
1. In the terminal of your choice, cd into `Canvas-Code > backend > chromeApiServer`. 
2. Type in `mvn spring-boot:run` to start up the app. 
    1. If you have a specific profile you wish to run, you will enter `mvn spring-boot:run -Dspring-boot.run.profiles=[profilename(s)]`
3. You should see the application running in your terminal window. The app is now running

# Warnings
* Make sure you have configured your profiles correctly in the `pom.xml` file and updated the `application.properties` files under `resources`. If these are not configured, you may run into a NullPointerException