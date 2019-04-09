## Development Environment Setup

### Dependencies

To develop Brooklin, you need to have the following dependencies installed:  
1. Gradle (https://docs.gradle.org/4.10.3/userguide/installation.html)
2. JDK 8+ (https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
3. Git (https://git-scm.com/downloads)
4. Python 2.3+ (https://www.python.org/downloads/)

### IDE
If you do not have a Java IDE set up, you can download and install the latest version of IntelliJ IDEA Community Edition for your platform at https://www.jetbrains.com/idea/download/.

## Building, Testing, and Publishing Brooklin

- To clone the Brooklin repository, run the following command from termina/command line:
   ```bash
   git clone https://github.com/linkedin/brooklin.git
   ```

> Note: If you are on Windows, please replace gradlew with gradlew.bat

- To build Brooklin and run all tests:

  ```bash
  ./gradlew clean build
  ```

- To run unit tests:
   ```bash
   ./gradlew test
   ```

- To release the Brooklin binaries into local Maven repository: 
   ```bash
   ./gradlew publishToMavenLocal
   ```

- To build the Brooklin tarball:
   ```bash
   ./gradlew releaseTarGz
   ```

- To generate IntelliJ project (ipr) files:
   ```bash
   ./gradlew idea
   ```

- To generate Eclipse project files:
   ```bash
   ./gradlew eclipse
   ```

## Contributing to Brooklin

- Contributions are accepted in the form of [Pull Requests](https://help.github.com/articles/using-pull-requests/). 

- Before submitting a Pull Request, please, make sure your changes are building and passing all tests with the latest code in the `master` branch of the Brooklin upstream repo. Please, follow the instructions on [this page](https://help.github.com/articles/syncing-a-fork/) to learn how to sync a fork with an upstream repository.

- Please, take a moment to read our [Contribution Guidelines](https://github.com/linkedin/Brooklin/blob/master/CONTRIBUTING.md) before submitting patches or opening issues.
