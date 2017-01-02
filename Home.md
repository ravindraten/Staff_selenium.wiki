### **Welcome to the Staff_selenium wiki!**
Clone the application into a folder and then start the application using the command 

java -jar guru*******.jar

Application link: https://github.com/PA-Reporting/staff


## How to execute the tests?
- Clone the repository into a folder on your system.
- Then, import the "Staff" project in Eclipse IDE.
- Now once ready, update the Maven project to download all the required artifacts.
- Download selenium webdriver(2.53.1) from below link and place it into a particular folder. 
http://selenium-release.storage.googleapis.com/index.html?path=2.53/
- Next, start webdriver on your local by using following command-
"java -jar selenium-server-standalone-2.53.1.jar"
- Right click testng.xml and runAs--> TestNG suite

## How to execute same test on different browsers?
- Download and place chrome and IE drivers in a folder. http://www.seleniumhq.org/download/
- Under CommonFunctions.java file in openBroser() method change chrome driver path         
**EX: System.setProperty("webdriver.chrome.driver","C:\\Windows\\chromedriver.exe");**
- Repeat the above steps for adding Microsoft edge (Only on Windows 10) and for Internet explorer.
- Enter the browser value parameter in testng.xml file
- Right click testng.xml and runAs--> TestNG suite

## How to execute single test?
- Open testng.xml
- A sample method tag is been commented. Un-comment and then execute the xml to run single method


## Test Coverage:(14 Tests)
1. Register New User. 
2. View, edit, delete and query of both Staff and Branches. 
3. Pagination is enabled when viewing the Staff. 
4. The logged in account information can be viewed/edited from the Account Menu. 
5. Login/Logout as existing user.
6. Different browser tests.

## Advantages of this framework
1. All tests can be run on multiple browsers at the same time when Selenium grid is configured.
2. Common functions are written in one file and re-used in different tests.
3. Easy maintenance.
