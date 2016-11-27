Welcome to the jest wiki!

We will follow the steps to 

1. **Build JAR archive of a `demo` project**

    The `demo` project is an application based on JPA. Actual application functions of `demo` project is not relevant to this discussion. 

    The `demo` project is built and packaged into a `jest-demo.jar` by simple `ANT` script
    
-------
     $ cd demo
     $ ant
     Buildfile: /Users/ppoddar/workspace/jest/demo/build.xml
     compile:
     jar:
        [echo] creating jest-demo.jar
      BUILD SUCCESSFUL
     Total time: 498 milliseconds

------------------   

   The content of `jest-demo.jar` is shown below:

------------------
      jar tvf jest-demo.jar 
         103 Sat Nov 26 23:01:06 CST 2016 META-INF/MANIFEST.MF
         841 Sun Nov 20 20:35:06 CST 2016 classes/META-INF/persistence.xml
         283 Sun Nov 20 20:29:16 CST 2016 classes/domain/Movie.class
       21007 Sun Nov 20 14:58:44 CST 2016 lib/commonj.sdo-2.1.1.jar
     8318722 Sun Nov 20 10:30:24 CST 2016 lib/eclipselink-2.5.0.jar
      162126 Sun Nov 20 10:30:52 CST 2016 lib/javax.persistence-2.1.0.jar
      539705 Sun Nov 20 14:58:32 CST 2016 lib/postgresql-9.1-901.jdbc4.jar
----------------

  All classes are in `classes/` , all dependencies in `lib/` directory.
  Because `demo` is a JPA application `javax.persistence-2.1.0.jar` is in `lib/` directory.

  The important part of packaging is location of `classes/META-INF/persistence.xml`. This descriptor
  location is necessary for JEST to find the persistence units.
 
2. Add some jest to `demo` project to build an WAR

     JEST will add to `jest-demo.jar` to make a `demo.war`. The additions are a `jest.jar` which contains `JESTServlet` and other JEST classes plus a `web.xml` and a different packaging structure ready for deployment.

   The jest is added by another `ANT` script as follows

------------------------------
    $ ant -Dapp.name=demo -Dapp.jar=./demo/jest-demo.jar

    Buildfile: /Users/ppoddar/workspace/jest/build.xml
    check-app:
     [echo] Adding jest to:
     [echo] Application name=demo
     [echo] Application archive ./demo/jest-demo.jar
    fetch-dependencies:
      [get] Getting: https://repo1.maven.org/maven2/org/apache/tomcat/servlet-api/6.0.48/servlet-api-6.0.48.jar
      [get] To: /Users/ppoddar/workspace/jest/lib/servlet-api.jar
      [get] Getting: https://repo1.maven.org/maven2/org/json/json/20160810/json-20160810.jar
      [get] To: /Users/ppoddar/workspace/jest/lib/json.jar
    compile:
    createJar:
      [jar] Building jar: /Users/ppoddar/workspace/jest/jest.jar
    jestify:
     [echo] Creating Web Application Archive demo.war
    [mkdir] Created dir: /var/folders/fy/dmnn9py10fj8mc210fhjvtgh0000gn/T/null42482948
    [unzip] Expanding: /Users/ppoddar/workspace/jest/demo/jest-demo.jar into tmp/WEB-INF
     [echo] adding jest.jar to application
      [jar] Building jar: /Users/ppoddar/workspace/jest/demo.war
    BUILD SUCCESSFUL
    Total time: 2 seconds
-------------------------------


3. Deploy `demo.war` to Servlet Container 

Start a Servlet Container. This example uses Tomcat.

---------------------
     $ ant deploy
---------------------


4. Verify
 
------------------------
     $ open http://localhost:8080/demo/
------------------------