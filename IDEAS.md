## WHAT DO YOU WISH TO DO BY USING VOLTRAN?

* I wish to use voltran as maven plugin
* I wish to use voltran as gradle plugin
* I wish to use voltran by CLI
* I wish to use voltran as aggregator of Microservice
* When I trigger any phases supported by tools above, It should download J9 Modules from public repositories.
  - It should look at module-info.java file.
  - It should resolve dependencies. _(How will it resolve a J9 module into a maven/gradle artifact - with its groupId and artifactId?)_
  - It should download public j9module repositories.
* It should provides specifications to create j9module repositories. It might be a jsr.
* It should support commands below:
  - mvn voltran:jdeps / voltran:deps
  - mvn voltran:jlink / voltran:link
  - mvn voltran:compile, voltran:package, voltran:install, voltran:deploy
  - vrn jdeps, vrn jlink, vrn compile, vrn package, vrn install, vrn deploy

## WHAT ARE THE PARTS OF VOLTRAN?
## voltran-core
## voltran-cli
## voltran-aggregator
## voltran-maven
* VRN-0   : Validate module-info.java exists on maven validate phase
* VRN-1   : Put artifact into specified module-path when mvn install executed
* VRN-2   : Create j9m artifact into target folder when mvn package executed
* VRN-3   : Copy artifacts not exists in module-path from local mvn repository

## voltran-gradle