# This guide is intended to help you set up SonarQube on your machine and Run the Analysis. 

SonarQube collects and analyzes source code, measuring quality and providing reports for your projects. It combines static and dynamic analysis tools and enables quality to be measured continuously over time.  Everything that affects our code base, from minor styling details to critical design errors, is inspected and evaluated by SonarQube, thereby enabling developers to access and track code analysis data ranging from styling errors, potential bugs, and code defects to design inefficiencies, code duplication, lack of test coverage, and excess complexity.

## Steps to set up SonarQube 

Step 1: Head to www.SonarQube.org and click download in the upper right corner, choose the Free Community Version. 

Step 2: Locate the downloaded file and unzip it if necessary, open the file and head to the bin folder and then choose the appropriate version that corresponds to your machine. 

Step 3: Open a terminal window and double check if you have the latest version of Java (Currently Java 11.0.6)
      
      Step 3.1: If you find that you do not have the latest version of Java, please update it as it is necessary          
                for SonarQube to run properly and for the server to have an efficient response time. 
      Step 3.2: (MAC USERS) ensure that you have docker running in the background and run the following commands
                 Docker run -d --name sonarqube -p 9000:9000 sonarqube:7.5-community
                 Followed by:
                 docker ps (this command helps you check that the server has started) 

Step 4: In your terminal, navigate to the bin folder of the downloaded SonarQube file and then navigate to the      
        appropriate version of your machine. 

Step 5: Run SonarQube server, for Mac users this step includes running the following command
        
               ./sonar.sh start
        
For Windows Users, this step includes running the command
        
               start sonar.bat 

Step 6: Wait for the command to finish executing then head to your browser and navigate to localhost:9000 

Step 7: Login using the default username and password. Username: admin, Password: admin. 

Step 8: Once logged in, choose to create a new project from the homepage of your server. 

Step 9: Create a project key with the name GuideMe and choose a display name of your liking then click the set up   
        button.

Step 10: Generate a token for your project by entering a name for it, ex: GuideMeToken, then click on continue.

Step 11: You will then be allowed to choose the language in which your project was written, in our case it is under the "other" category. 

Step 12: For Mac users only: You will need to choose the version that corresponds to your machine and download **SonarScanner** from the following link: https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/ 

Step 13: Once downloaded, locate the SonarScanner folder and move it into your project's folder.  

Step 14: Open a new terminal window and navigate to the SonarScanner folder within your project. 

Step 15: Return to your browser and copy the command generated in the last active page you reached, located at the bottom of the page.

Step 16: run the command in the terminal window to obtain the results of SonarQube Analysis. 

Step 17: Check the results in your localhost server. 

For more information please check the video tutorial at: https://drive.google.com/file/d/19a4liLe2XxrG4UcDft8fpTYYm8ctPJsn/view

 