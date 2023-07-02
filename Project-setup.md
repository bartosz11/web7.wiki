# Project setup
[![](https://repo.bartosz.one/api/badge/latest/releases/one/bartosz/web7?color=40c14a&name=web7%20version)](https://repo.bartosz.one/#/releases/one/bartosz/web7) 

1. Set up a Gradle / Maven project with your IDE of choice. I recommend using Gradle and IntellIJ IDEA.

<details>
  <summary>Maven specific steps</summary>

  ### Maven 

  2. Add my repo to your Maven repositories:
   
  ```xml
    <repository>
      <id>bartoszs-repo-releases</id>
      <name>bartosz's repo</name>
      <url>https://repo.bartosz.one/releases</url>
    </repository>
  ```

  3. Add web7 to your Maven dependencies: (Remember to replace VERSION with actual version you can see at the top of this page!) 
   
  ```xml
    <dependencies>
      <dependency>
        <groupId>one.bartosz</groupId>
    	<artifactId>web7</artifactId>
    	<version>VERSION</version>
      </dependency>
    </dependencies>
  ```
</details>

<details>
  <summary>Gradle specific steps</summary>

  ### Gradle

  2. Add JitPack to your Gradle repositories:

  ```groovy
    maven {
      url "https://repo.bartosz.one/releases"
    }
  ```

  3. Add web7 to your Gradle dependencies: (Remember to replace VERSION with actual version you can see at the top of this page!) 
    
  ```groovy
    dependencies { 
        implementation 'one.bartosz:web7:VERSION'
    }
  ```

  Example build.gradle using Groovy DSL looks like this:

  ```groovy
    plugins {
        id 'java'
        id "com.github.johnrengelman.shadow" version "7.1.2"
    }

    group 'org.example'
    version '1.0-SNAPSHOT'

    repositories {
        //Maven central isn't required by web7 but it's used by lots of packages you'll probably use sooner or later
        mavenCentral()
        maven {
          url "https://repo.bartosz.one/releases"
        }
    }

    dependencies {
        //Remember to replace VERSION with actual version you can see at the top of this page!
        implementation 'one.bartosz:web7:VERSION'
    }

    sourceCompatibility = targetCompatibility = 1.8
    compileJava.options.encoding = 'UTF-8'
    mainClassName = 'org.example.webapp.MainClass'
  ```

  You can build your finished project with shadowJar task. It will output a jarfile in build/libs directory.
</details>

4. Refresh Gradle / Maven settings in your IDE.
5. Create src/main/java directory if your IDE didn't do that already.
6. Create a package and main class. Make sure the path matches what you've declared in build.gradle or pom.xml.
7. Continue with [[Getting started]].
