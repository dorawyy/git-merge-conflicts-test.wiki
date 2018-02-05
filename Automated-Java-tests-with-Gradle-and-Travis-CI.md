Ref: [Automated Java tests with Gradle and Travis CI](https://medium.com/@mglover/automated-java-tests-with-gradle-and-travis-ci-a6c8897231a2)

## Workflow

1. IDE(Eclipse, IntelliJ) can be used to manage code
2. Gradle builds project, can also be used to run test suites
3. Github manage remote repo, also integrates with Travis-CI
4. Travis-CI use a single `.travis.yml` file to manage continuous integration: compile the code in a Docker container, then run test suites using Gradle
5. Travis-CI provides a web-based console for CI result details 


## Tests

1. Create tests inside Java project `Test` folder, some `Test` classes (for example, JUnit test)


## Travis-CI

When you run a build, __Travis CI clones your GitHub repository into a brand new virtual environment and carries out a series of tasks to build and test your code__. If one or more of those tasks fails, the build is considered broken. If none of the tasks fail, the build is considered passed, and Travis CI can deploy your code to a web server, or application host.

* [Core Concepts](https://docs.travis-ci.com/user/for-beginners)
* [Getting Started](https://docs.travis-ci.com/user/getting-started/)
* [Customizing the Build](https://docs.travis-ci.com/user/customizing-the-build/#The-Build-Lifecycle)
* [Building a Java project](https://docs.travis-ci.com/user/languages/java/)