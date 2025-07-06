# JDBC

- Python library Jaydebeapi
- 2 jar files: jdbc-4.50.10.1.jar, bson-3.8.0.jar (or similar versions)
  - jdbc jar file can be found in Informix installation
  - bson jar file we found in DBeaver installation
- place both files into some system shared directory like /usr/share/java/

- set in config file:
```
  connectivity: "jdbc"
  jdbc:
    driver: "com.informix.jdbc.IfxDriver"
    libraries: "/usr/share/java/jdbc-4.50.10.1.jar:/usr/share/java/bson-3.8.0.jar"
```
