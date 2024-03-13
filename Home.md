# Webhook integration in EFES

##Deployment:

### Voraussetzungen:

jars nach /webapps/ROOT/WEB-INF/lib
* [json-simple-1.1](https://code.google.com/archive/p/json-simple/downloads)
* [log4j-1.2.14](https://mvnrepository.com/artifact/log4j/log4j/1.2.14)


jars nach /sw/jetty/lib
* [org.eclipse.jgit](https://mvnrepository.com/artifact/org.eclipse.jgit/org.eclipse.jgit/6.7.0.202309050840-r)

PullRepo.java als .jar exportieren nach /ROOT/WEB-INF/lib (Z.b in Eclipse)

/ROOT/WEB-INF/web.xml in servlet configuration als kind von <web-app>

`<servlet>
    <servlet-name>PullRepo</servlet-name>
    <display-name>PullRepo</display-name>
    <description>Endpoint for git webhook</description>
    <servlet-class>org.cceh.PullRepo</servlet-class>
  </servlet>`

 
unter <!-- URL space mapping --> 

`
  <servlet-mapping>
    <servlet-name>PullRepo</servlet-name>
    <url-pattern>githook</url-pattern>
  </servlet-mapping>`

url-pattern definiert die URL unter dem der Webhook zu erreichen ist. 
***


