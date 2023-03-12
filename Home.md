# What is Canvas Code Grader?
For our Master's Capstone, we are tasked with addressing an issue for Seattle University's (SU's) grading process for introductory computer science courses. Over two quarters, we scoped the issue and developed a Chrome extension for SU Canvas to simplify the student submission and grading process for coding assignments. 

# Project Overview
Canvas is widely used in the Seattle University CS department for course material sharing and assignment submissions. However, code assignment submission for core CS courses like Programming and Problem Solving I and II, and Data Structures, is currently handled separately. Students in these classes usually submit their code by copying their files to the department’s CS1 Linux Server and running an instructor provided script to perform compilation checks, in addition to copying the files to a grading location. Instructors must prepare the submission script for each assignment and produce their own solution to enforce deadlines. Instructors and graders also connect to CS1 to review, test and grade the assignments. Finally, instructors and graders enter the grades in Canvas. In some sections, students upload the code files to Canvas, but then the instructor/grader must manually download, compile, and run the code on their own. If any of the submitted code fails to compile, the student will not get credit for the assignment. To alleviate this manual submission process for students, graders, and instructors, this project intends to simplify the code assignment submission process by 1) allowing students to submit their code files on Canvas, 2) evaluate student code on submissions and provide live feedback, and 3) enable instructors and graders to view and execute the code in Canvas while grading.

# Solution
Our solution is a browser extension, starting with a chrome extension application that has oAuth2/SSO login with Canvas. Both the students and the instructors will download the extension onto their browser and sign in their Canvas accounts to grant file read permissions for students and file read and write permissions for instructors and graders. The V1 extension will implement an overlay onto Canvas, showing an evaluate submission button that students will click evaluate the code files before submitting the assignment on Canvas. The results of evaluation will be displayed on the Canvas page, indicating a successful pass, or a failure with the accompanying error message, so they can address the issues and resubmit. Instructors will upload their evaluation scripts to Canvas for their given assignments so our extension can access the files during execution of code. Instructors and graders will have an overlay view in Canvas of the submitted assignment alongside the rubric. The overlay will execute the student’s submitted code and return the results. The code will be in read only view, to avoid editing the student’s submission.

# Documentation
We have documented our architectural design for the entire system, as well as provided guides for setting up each component of the extension application. Please review the links below to learn more about our application. 

[Technical Specification Doc](https://github.com/Canvas-Code-Capstone/Canvas-Code/wiki/Canvas-Code-Grader-Technical-Specification)

[Canvas Code Grader Set Up Guide](https://github.com/Canvas-Code-Capstone/Canvas-Code/wiki/Canvas-Code-Grader-Extension-Set-Up-Guide)

[Canvas Code Grader SSH Terminal Set Up Guide](https://github.com/Canvas-Code-Capstone/Canvas-Code/wiki/Canvas-Code-Grader-SSH-Terminal-Set-Up-Guide)

[Canvas Code Grader Spring-Boot Set Up Guide](https://github.com/Canvas-Code-Capstone/Canvas-Code/wiki/Canvas-Code-Spring-Boot-Set-Up-Guide)

[Canvas Code Grader API Documentation](https://github.com/Canvas-Code-Capstone/Canvas-Code/blob/master/backend/chromeApiServer/swagger.yaml)

# Developers
[fkogge](https://github.com/fkogge),
[gaaliciA1990](https://github.com/gaaliciA1990),
[hectorJH](https://github.com/hectorJH),
[oshamoil](https://github.com/oshamoil),
[Silvuurleaf](https://github.com/Silvuurleaf),
[SanchitaJain4](https://github.com/SanchitaJain4)



