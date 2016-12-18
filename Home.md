Welcome to the jest wiki!

We will follow the steps to 

1. **Build JAR archive of a `demo` project**

    The `demo` project is an application based on JPA. Actual application functions of `demo` project is not relevant to this discussion. 

    The `demo` project is built and packaged into a `jest-demo.jar` by simple `ANT` script
    
-------
```
     $ cd demo
     $ ant
     Buildfile: /Users/ppoddar/workspace/jest/demo/build.xml
     compile:
     jar:
        [echo] creating jest-demo.jar
      BUILD SUCCESSFUL
     Total time: 498 milliseconds
```
------------------   
   The content of `jest-demo.jar` is shown below:

------------------
```
      jar tvf jest-demo.jar 
   103 Sat Dec 17 14:55:38 CST 2016 META-INF/MANIFEST.MF
   193 Sat Dec 17 14:55:40 CST 2016 domain/Actor.class
   500 Sat Dec 17 14:55:40 CST 2016 domain/Movie.class
   283 Sat Dec 17 14:55:40 CST 2016 domain/Person.class
   902 Thu Dec 08 19:28:50 CST 2016 META-INF/persistence.xml
```
----------------

  Contains only domain classes and `META-INF/persistence.xml`. Later is important for JEST to function later.

2. Add some jest to `demo` project 

     JEST will assemble `jest-demo.jar` into an web-eabled application. 
The additions are a `jest.jar` which contains `JESTServlet`, a `Launcher` that starts an embedded web container and web resources such as few  JavaScript/CSS  files.
   The jest is added by another `ANT` script as follows

------------------------------
```
    $ ant -Dapp.jar=./demo/jest-demo.jar -Dapp.lib=demo/lib/*
```
------------------------------
    
This will assemble requisite artifacts and start an application with embedded Tomcat.


3. Visit  `http://localhost:8080/` to see the application
