Welcome to the jaxws-server-from-wsdl-maven wiki!
# Create a JAX-WS webservice using Maven
* Import the attached project into Eclipse IDE as an existing Maven project.
* Change “groupId” and “artifactId” based on the project (The context path of the final webservice created will depend on “artifactId”)
* Replace WSDL & XSD files with project specific files in “main/java/resources/” folder
* Replace “test.com/testweb” with values specific to project requirement. This will effect the final namespace created.
* Replace “TestWeb” in all files with the project requirement. For example, replace “TestWeb” with “StatusUpdate”.
* Replace “testOperation” in all files with the operation name based on project requirement. Add any additional operations based on requirement.
* Rename class “TestWebServiceImpl.java” based on project need (by replacing “TestWeb”). Also updated the code inside it to reflect the logic required for the project.
* Make sure to update web.xml & sun-jaxws.xml based on the above changes
> Note: This project has Maven target already included to run on Jetty server on port 8080

# Build and Run

`mvn clean`

`mvn jetty:run`