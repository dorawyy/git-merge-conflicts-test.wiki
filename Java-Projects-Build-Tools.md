## Ant
* The default Java project build tool (in Eclipse), build the project via `.xml`, which is generally name as `build.xml`
* As for executing, run `ant build.xml` directly, then do everything specified in the `build.xml` file

## Maven
* [tutorial video](https://www.youtube.com/watch?v=0CFWeVgzsqY&t=6s)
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
* Print more information to console, with parameter `-X`, for example: 
    ```
    mvn -X clean
    ```
* Check the `pom` file, and super pom: 
    ```
    mvn effective:pom

    # print the whole pom
    mvn help:effective-pom

    # print out the whole dependency tree
    mvn dependency:tree

    # download entire sources for all dependencies
    mvn dependency:sources

    # show the settings I use for my local Maven, and where local Maven repo is
    mvn help:effective-setting

    # generate Maven project script
    mvn archetype:generate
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
### POM (Project Object Model)
* Name
* Version
* Packaging
* dependencies:
* plugins: plugins needed to run everything in the project
### Multi-model Maven Project
* Import existing Maven project
* There are multiple `POM.xml` in one project

## Gradle: 
* build.gradle / gradlew (users can specify tasks inside this)

* Normal way: ? 