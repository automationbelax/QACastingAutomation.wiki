
# Tools
* Java 1.6 or superior http://www.oracle.com/technetwork/java/javase/downloads/index.html
* IntelliJ https://www.jetbrains.com/idea/download

# Record & Play
This is the most basic and oldest automation technique. It's the easiest one to implement and apply but at the same time the disadvantages are huge, due to its low maintainability, scalability and flexibility when application and amount of test cases grow.

## Practice
1. Install Firefox 46.0.1 https://ftp.mozilla.org/pub/firefox/releases/46.0.1/
2. Install Selenium IDE add-on for firefoox https://addons.mozilla.org/en-US/firefox/addon/selenium-ide/
3. Navigate to https://www.ranorex.com/web-testing-examples/vip/
4. Open up Selenium IDE. It will automatically start recording the actions performed by the user.
5. Perform actions on browser form to insert a new client: 
- Insert First name
- Insert Last name
- Select Gender
- Select category
- Click on Add button.
6. You will see that a new row will appear on the list with just added data. Right click on text and select option "Verify .."
7. Click on record button to stop recording.
8. You will see that for every action, a new step was added on steps list. 
9. Reduce execution speed. This could avoid possible timeout exceptions in case that the application is slower than test case run.
10. Execute test case by clicking on "Test case"
11. Test should run fine.

## Observations
Selenium IDE has 3 elements
### Command
This is the action performed over the element (Target) on screen. You can change it and select a different action for the step. Check "Reference" section for documentation (parameters, returns) of each Command available in Selenium IDE.
### Target
This is the locator of the element on the screen. Locator is an unique way to identify an element on a HTML document. A selection option will be displayed when selecting a recorded step (e.g. type | id=FirstName | John ) so user could check different ways to identify the element (id, css, xpath, etc).
*Clicking on "Select" will visually highlight the selected element on the browser. 
*Clicking on Find will allow user to select an element on screen by clicking on it.
### Value
This parameter is the value to interact with the target through the command. The most common use is to perform a type action (e.g. type | id=FirstName | John ) "John" will be the value to enter on "First Name" textfield.

## Conclusion
This is a very basic automation technique, so it's highly recommended to avoid it for scalable automation projects.
Take a look on this article: http://www.cio.com/article/3077286/application-testing/record-playback-automation-its-a-trap.html


## Maven dependencies
* Selenium Java 2.53.1
* Selenium Remote Driver 2.53.1
* JUnit 4 (any version)


