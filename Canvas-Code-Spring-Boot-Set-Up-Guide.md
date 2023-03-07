# Steps to set up the Spring Boot application
1. Clone the repo for [Canvas Code Grader](https://github.com/Canvas-Code-Capstone/Canvas-Code). 
     1. All dependencies should automatically load with the maven file. 
2. In your IDE, navigate to `backend > chromeApiServer > src > main > resources > application.properties`. Update the file to include the following:
    * `oauth.enabled=true`
    * `canvas.url=[enterYourCanvasURL]`
    * `canvas.secretKey=yourKeyHere`
    * `canvas.clientId=yourClientIDHere`
    * `canvas.clientSecret=yourClientSecretHere`

This will set the profile for running the program with your Canvas developer key, secrets and IDs.

![image](https://user-images.githubusercontent.com/32443614/223284995-fc5f6fd7-22b7-495d-806c-3b693978fb85.png)


3. Next, navigate to the `pom.xml` file and update the `profiles` section. You can either remove them completely or replace them with your profiles. This enables you to run the profiles with Maven, not just through Spring-Boot.

![image](https://user-images.githubusercontent.com/32443614/223285026-b6063190-e468-42d7-af8b-eba2233b5e3f.png)


4. After configuring your properties and updating the pom.xml, you can start up Spring Boot app one of two ways, either with the maven tab in your IDE or through the terminal. 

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