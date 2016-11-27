web.xml  url-pattern
WAR packaging

This [post](http://dmitryli.blogspot.mx/2013/02/serving-static-html-within-war-file.html) describes WAR packaging in simple terms.


we want a *landing page* which will invoke the D3 and other JavaScript modules. The two factors are url-pattern used in web.xml and WAR packaging structure. 
```
WEB-INF
  web.xml
META-INF
content
  jest.html 
```