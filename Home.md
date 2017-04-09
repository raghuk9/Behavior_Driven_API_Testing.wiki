Welcome to the Behavior_Driven_API_Testing wiki!

# Detailed Setup Instructions
_Courtesy Balaji Ramamurthy_
## Pre Requisites:
1. Install Soap UI latest version
2. Eclipse, Maven, m2e plugin, jUnit, Java 1.8 SDK
3. JMeter 3.1
4. Patience to learn, follow the below instructions and respond back with questions immediately ;)
5. If you are wondering why you are getting this task from me, please ping me on IM.

## Steps:
1. Create a new workspace in eclipse
2. Using Git GUI download the latest version of this project from Github and save it locally.
3. Import the project that was extracted to your newly created workspace
4. Perform a Maven Update (In Eclipse, right click on the project. Select Maven --> Update Project)
5. Import the BDD*.xml file in Soap UI
6. Double click Shopping, click play button, you should now see a moving cube in Soap UI window with a status called running on port 5555.
7. Go back to eclipse project, find config.properties and update your JMeter install directory there. Example: JMETER_HOME=C:/Jmeter/apache-jmeter-3.1
8. In the Jmx folder you will find 2 files with names AddingToGuestCartScenario.jmx, WishlistScenario.jmx, catId.csv. Get their absolute paths.
9. Update the value of JMX_FILE_LOCATION in the /com.photon.bdd/src/test/java/com/test/AddingToGuestCart.java to absolute path of AddingToGuestCartScenario.jmx
10. Update the value of JMX_FILE_LOCATION in the /com.photon.bdd/src/test/java/com/test/WishlistScenario.java to absolute path of WishlistScenario.jmx
11. Open the Jmx files and update them with the absolute path of catId.csv
12. Perform "mvn clean verify"
13. Report to me what your results are.# 

# Less Detailed Setup Instructions!!! :)
_Courtesy Raghu Krishnan_
## Setup
- Import the "BDD API Virtual-Service-Demo-soapui-project.xml" file into SoapUI.
- Start the Virtual Service in the imported "BDD API Virtual-Service-Demo" project

## To Run the test 
- Open command prompt in D:\Git\Behavior_Driven_API_Testing\CucumberAPITesting
- to create super fancy feature overview cucumber report, type "mvn clean verify"
OR
- to create simple cucumber report, type "mvn clean package"
