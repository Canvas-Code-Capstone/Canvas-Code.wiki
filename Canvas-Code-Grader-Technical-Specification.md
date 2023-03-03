# Overview 

This document contains all the technical specifications planned, implemented, and requirements to launch the Canvas Code extension.  

# Architecture 

We will be approaching this with the microservice pattern to enable a more dynamic and modular application that can be easily iterated upon in later versions. This design will also help us encapsulate sensitive data and manage data transfer more securely. Our backend design will use the SpringBoot framework in Java, and the frontend design will use React framework with JSX and webpack management to manipulate the DOM. 
![image](https://user-images.githubusercontent.com/32443614/222613470-a85c7781-e00d-463c-a1a9-d41dabcf261d.png)

Figure 1. Product Architecture Diagram 

To host our application, we will use a Seattle University Linux server. This will allow us to utilize the g++ capabilities that already exist in the Linux environment. Our program will ssh into the SU server, transparently to the customer, to establish a connection to compile and execute submissions. 

# Oauth2/SSO Flow 

To access Canvas’ API, we will follow Canvas’ OAuth2 protocol, designed to let third-party applications authenticate and perform actions on behalf of the user. This doesn’t require saving the users’ credentials. Canvas’ oAuth2 protocol, can be broken down into the four main steps listed below. 

1. Register the applications with the SU Canvas instance, completed through campus administration. When approved, the developer keys (Client ID & Secret) are used to begin the token exchange. 

2. Redirect the user to canvas using GET request for the redirect URL.  
   1. Canvas Oauth2 URL: 

`GET https://<canvas-install-url>/login/oauth2/auth?client_id=XXX&response_type=code&state=YYY&redirect_uri=https://example.com/oauth2response`

3. Once the redirect is approved by the user, the application will redirect the user to a login URI along with a response from the application. The response generates a code to generate an access key. 

4. A POST request is sent to login/oauth2/token with the code, client secret, and client ID. Canvas will respond with an Oauth access token that will allow the chrome extension to make requests to the Canvas API. 

![image](https://user-images.githubusercontent.com/32443614/217691139-e146762f-5b3c-4e99-b2d3-de323008d9be.png)

Figure 2. User Authentication with Oauth 

# Scenarios 

For this workflow, we have two scenarios, 1) student submission and 2) instructor/TA grading. In figures 3 and 4, we walk through the process for what the student and instructor can expect their workflows to be based on the browser extension design. 
 
![image](https://user-images.githubusercontent.com/32443614/217691200-b90f2dd3-aea2-4aaa-882c-51c2fa328078.png)

Figure 3. Code Execution Sequence Diagram for student on a custom server 
 
![image](https://user-images.githubusercontent.com/32443614/217691236-fb7bec33-250d-42b4-883b-cca3352f53c6.png)

Figure 4. Code Execution Sequence Diagram for Instructor on a custom server 

Our end-to-end happy path scenario, involving both the student and teacher is detailed below: 

1. Both the Student and Instructor/Grader will login into the extension with their Canvas accounts to grant permissions for the Canvas Code Grader extension. 

2. **Instructor** uploads the evaluation script (makefile) for the given assignment to Canvas after creating their assignment. This is only required if the assignment must meet their code structure requirements (Ex: Hello World)

        a. The instructor must create a folder in their Files section on Canvas, named after the assignment ID associated with their created assignment.
                i.  This is found in the URL of Canvas and is a number. This is used to search for the file associated with the assignment.
        b. The evaluation script must be uploaded to the created folder and named _makefile_
                i. Students will not be able to validate their submission if the evaluation script is absent. 

3. **Student** checks to see if their code files pass the evaluation test before submitting their code: 

        a. A student will see the extension injected _Evaluate_ button on the assignment page. 
        b. When clicking the Evaluate button, the student selects the files they want to validate for this assignment.
                 i. If the assignment doesn’t have an instructor provided evaluation script, the assignment will need to inform the student to upload their _makefile_ with their submission. 
        c. Once the files are selected, the student clicks OK to start the evaluation. 
                 i. The extension makes a `POST` request to our backend API server with the uploaded files as a parameter of the type multipart/form-data. 
                 ii. An API is invoked that will compile their assignment using the evaluation script provided by the instructor or student. 
                 iii. A success Boolean (pass/fail) is returned along with the compiler output if there is a compilation error.
                                  1. Upon successful evaluation, the student is shown a success message that the files are ready for submission on Canvas. The evaluate does not submit the files on behalf of the students.  
                                  2. If the evaluation fails, a small portion of the error message is displayed to the student, which they can use to correct errors in the submission and try again. 
                                  
4. After successful submission, the instructor/grader can grade the submission from within the Canvas via the Chrome extension:  

        a. The instructor opens the Canvas SpeedGrader for the assignment to grade the student’s submission. 
        b. Upon page load, an API is invoked on the backend server to fetch the student’s submission files and the evaluation script associated with the assignment.  
                i. The backend writes the files to a submission directory and return a response to the extension that contains the names of the files, their contents (code), and the name of the submission directory. 
        c. The extension renders the read-only view of the code and a terminal window by parsing the API response. 
                i. The read-only view of the code will be built using the code and names of each file from the API response. 
                ii. In the terminal window, the extension automatically connects to the SU-hosted Linux environment via SSH and navigates to the submission directory. 
        d. The instructor can click through each submission file using the tab of the read-only view to examine the contents. 
        e. The instructor will either navigate to the terminal interface, located below the read-only view of the student’s code, or press the build button, to execute the code. 
                i. Button:  
                        1. First the grader clicks on the build button. The code will be automatically compiled. The terminal view will display the commands ran to compile the submission.  
                        2. The executable file will be displayed in highlighted font in the open directory created, leaving the following commands on the terminal: “./”.   
                        3. The instructor will then need to input the name of the executable file in command line, `./<NameOfExecutable>` and hit enter. This will establish the SSH connection and the grader can interact with the program during run time. 
                        4. To terminate the program, the grader will click on the stop button. 
                ii. Terminal:  
                        1. First, the grader will compile the code using the makefile, which will produce the executable file. 
                        2. Then, the grader will run the executable file. 
                        3. With full SSH access, the grader is free to interact with and terminate the program, if necessary. 
        f. After assessing a student’s submission, the instructor will open the student drop down menu in the Canvas UI, select the next student submission to assess and repeat steps 4b-4e. 


# System Architecture

## High Level Overview

Chrome Extension 
*  Connects directly to the SeattleU Hosted server via SSH 
*  Makes API calls to the Spring Boot App 
*  Compile/execute code on the SeattleU Hosted Server through the embedded terminal 

Spring Boot App  
*  Runs in the SeattleU Hosted Server 
*  Makes external Canvas API calls via REST 
*  Create submission directory locally on the SeattleU Hosted Server 


Figure 5. Canvas Code Extension Architecture

## Student View – Frontend **WIP**

Using Reacts framework and integration with webpack, we can package the frontend components to render on Canvas’ pages using static references of our code.  
Explanation of chrome extension message passing (content, injection, background script) 

Manifest Json V3 

Sequence Diagram from students POV 
Window: 

Document Object Model (DOM):  

Content/DOM Model 

 
![image](https://user-images.githubusercontent.com/32443614/217692893-69bc836b-5b79-4b80-b379-2586751ee54d.png)

Figure 6. Extension Content 

![image](https://user-images.githubusercontent.com/32443614/217692940-1af54f40-d84e-4a0e-bf72-4bb703ed9200.png)

Figure 7. DOM Model 

## Instructor View – Read-Only Code View and SSH Terminal 

We are providing a read-only view of the student code submission files and a terminal window where the instructor can execute the student submission files within the Canvas SpeedGrader UI.  

![image](https://user-images.githubusercontent.com/32443614/217692186-9651097c-d86f-46e7-b103-ff9384b3fe07.png)

Figure 8. Canvas Code Extension Architecture 

Diagram 9 shows the sequence of events and interactions between each component of the SSH solution, including the external API call to Canvas. 

**NEED NEW IMAGE**

Figure 9. SSH Full Sequence Workflow 

Below, the diagrams 10-13 are sections of Figure 6, separated for readability. 

![image](https://user-images.githubusercontent.com/32443614/217692398-81956798-1750-4235-8c99-31b645d2c786.png)

Figure 10. Creating the Read-Only View 

![image](https://user-images.githubusercontent.com/32443614/217692470-d1c20f3f-1c29-4863-8505-f04d48525955.png)

Figure 11. Connect to Terminal Submission Direction in SSH Server 

![image](https://user-images.githubusercontent.com/32443614/217692508-ecc6815e-d782-432b-a0e6-c0605549f623.png)

Figure 12. Instructor Executes Code and Grades Assignment 

![image](https://user-images.githubusercontent.com/32443614/217692537-48c01463-fbf5-4ba4-b2c6-3d73aaf034bf.png)

Figure 13.  Instructor Exits SpeedGrader or Switches Students 

### Execute Code using Terminal Commands 

The instructor has full access to the SU-hosted server, via the SSH terminal. They handle executing the makefile to build the code and create the executable.  

![image](https://user-images.githubusercontent.com/32443614/217692640-b3d7cc59-b495-491a-8701-dc963979b808.png)

Figure 13\. Execute Code via Terminal 

### Execute Code using Build Button 

Pressing the build button should automatically input commands into the terminal 

![image](https://user-images.githubusercontent.com/32443614/217692712-2e7e2516-cea1-46d8-880f-0b6cea411eaf.png)

Figure 14. Execute Code via Extension Build Button 

