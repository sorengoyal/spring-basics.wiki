## Gradle
Error:  Unsupported class file major version 64

Explanation: Gradle is using Java 20 runtime which is not the same that was used to write the code. (major version 64 corresponds to Java 20)

Solution: Lower the Java runtime by going to Preferences -> Build, Execution, Deployment -> Gradle -> Update gradle JVM to 18.

## Spring
Link to a fully implemented application - https://github.com/scaleracademy/taskmanager_spring_java

## App Architecture
https://medium.com/sahibinden-technology/package-by-layer-vs-package-by-feature-7e89cde2ae3a
