#### 1. Prerequisites:
 + Maven 3 (http://maven.apache.org/ref/3.0/)
 + JDK 8 (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
 + Postgresql 9.3 (https://www.postgresql.org/download/)

#### 2. How to import source code into Eclipse project:
 + Open _**Eclipse Mars**_ and choose _Import Existing Projects into Workspace_.

#### 3. 1st-run setup:
 + Setup database:
   - Create role named `veazy` password `veazy`:
            
            CREATE ROLE veazy WITH LOGIN CREATEDB PASSWORD 'veazy';

   - Create database named `veazy_system` with created role `veazy`:
            
            CREATE DATABASE veazy_system;

#### 4. How to build and run the application:
 + Execute the following command from the command prompt to build the application:
            
            mvn clean install

      - To skip automation tests: add `-DskipTests` param

                mvn clean install -DskipTests

 + To run the application, execute the following command:
            
            mvn tomcat7:run

#### 5. Access the application from browser at:
           
            http://localhost:8080/Veazy/
