# Setup Environment
- [Deployment on Ubuntu](https://github.com/eugenp/REST/wiki/Deployment-on-Ubuntu)
- [Setup Maven](https://github.com/eugenp/REST/wiki/Setup:-Maven)
- [Setup Tomcat](https://github.com/eugenp/REST/wiki/Setup:-Tomcat)


# Very basic deploy
```
/opt/tomcat/bin/catalina.sh stop

cd /opt/git/java-stackexchange/
git pull
/opt/maven/bin/mvn clean install

cd /opt/git/stackexchange2twitter/
git pull
/opt/maven/bin/mvn clean install

rm -Rf /opt/tomcat/webapps/stackexchange2twitter.war
cp /opt/git/stackexchange2twitter/target/stackexchange2twitter-0.1-SNAPSHOT.war /opt/tomcat/webapps/stackexchange2twitter.war

echo "" > /opt/tomcat/logs/catalina.out
/opt/tomcat/bin/catalina.sh start
cd /opt/tomcat/logs/

echo "Done"
```