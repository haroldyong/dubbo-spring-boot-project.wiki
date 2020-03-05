1. source copy from https://github.com/haroldyong/spring-context-support into module (dubbo-spring-boot-autoconfigure-compatible)
2. change dubbo-spring-boot-project/pom.xml  =>  <revision>2.7.4.1</revision>
3. use "mvn clean apache-rat:check -Drat.numUnapprovedLicenses=600 package -D maven.javadoc.skip=true -DskipTests=true" in the root .
4. done.





ps:
somebody say " mvn clean package -Dlicense.skip=true -Drat.ignoreErrors=true " , but it can not work.