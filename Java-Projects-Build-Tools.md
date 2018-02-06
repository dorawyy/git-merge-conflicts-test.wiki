## Ant
* The default Java project build tool (in Eclipse), build the project via `.xml`, which is generally name as `build.xml`
* As for executing, run `ant build.xml` directly, then do everything specified in the `build.xml` file

## Maven
* Build config file: `pom.xml`
* Default locations:
    * source code: `src/main/java`
    * test code: `src/test/java`
### Major Maven Commands
* Compile the source code using the `maven-compiler-plugin:compile` plugin, and a `target` folder will be created
    ```
    mvn compile 
    ```
* Compile the test code using the `maven-compiler-plugin:testCompile` plugin, and a `test-classes` folder got created inside the `target` folder;__Using this command, both source code and test codea are compiled.__
    ```
    mvn test-compile 
    ```
* Clean the `target` directory: (the `target` directory will be removed) 
    ```
    mvn clean
    ```
* Run JUnit test files (make sure compile source files and test files before this)
    ```
    mvn test
    ```
### Maven Build Lifecycle
* validate
* compile
* test
* package (create the `.jar`)
* integration test
* verify
* install --> if run this command, Maven will execute all steps above (copy the generated `.jar` to local Maven repository, i.e. in the `target` directory)
* deploy



## Gradle: 
* build.gradle / gradlew (users can specify tasks inside this)

* Normal way: ? 