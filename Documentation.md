# Build and Deployment
## Requirements
Project requires Java 8 or later with properly configured `JAVA_HOME` enviroment variable.
## Build
In order to build deployable archive, run the following command in project's root directory:
```
./mvnw clean install package
```
*(`./mvnw` for Linux and Unix, `./mvnw.cmd` for Windows)*

After build is done, directory `target` contains deployable `ROOT.war` (you can also download [pre-build archive](https://github.com/sylen1/PB138-project/raw/master/docs/ROOT.war)).

## Deploy
1. install and run [eXist database](http://exist-db.org/exist/apps/homepage/index.html)
2. import [database.xml](https://github.com/sylen1/PB138-project/blob/master/database.xml) into database
3. download [ROOT.war](https://github.com/sylen1/PB138-project/raw/master/docs/ROOT.war) and deploy to jetty container

Please note that pre-build archive assumes:
- eXist runs on port `8080`
- eXist username is `admin`
- eXist password is empty
- name of the document is `database.xml`

If you wish to change configuration, please edit `src/main/resources/application.properties` and rebuild the project.