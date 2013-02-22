Build and Deploy instructions

## Initial Setup
- [Deployment on Ubuntu](https://github.com/eugenp/REST/wiki/Deployment-on-Ubuntu)
- [Setup Maven](https://github.com/eugenp/REST/wiki/Setup:-Maven)
- [Setup Tomcat](https://github.com/eugenp/REST/wiki/Setup:-Tomcat)
- [Setup MySQL](https://github.com/eugenp/stackexchange2twitter/wiki/Setup:-MySQL)


```
sudo mkdir -p /var/log/stackexchange/
sudo chown -Rf ubuntu:ubuntu /var/log/stackexchange/

sudo mkdir -p /opt/stack/
sudo chown -Rf ubuntu:ubuntu /opt/stack/
touch /opt/stack/twitter.properties
echo "TODO: fill in this properties file with the right credentials for the twitter apps"
```

## Basic Build
```
cd /opt/git/java-stackexchange/
rm -rf cd /opt/git/java-stackexchange/target
git pull
/opt/maven/bin/mvn clean install -Dmaven.test.skip=true

cd /opt/git/stackexchange2twitter/
rm -rf cd /opt/git/stackexchange2twitter/target
git pull
/opt/maven/bin/mvn clean install -Dmaven.test.skip=true

echo "Done"
```

## Basic Deploy
```
/opt/tomcat/bin/catalina.sh stop
sleep 1

rm -rf /opt/tomcat/webapps/stackexchange2twitter.war
rm -rf /opt/tomcat/webapps/stackexchange2twitter
rm -rf /opt/tomcat/work/Catalina/localhost/stackexchange2twitter/

echo "" > /opt/tomcat/logs/catalina.out

cp /opt/git/stackexchange2twitter/target/stackexchange2twitter-0.1-SNAPSHOT.war /opt/tomcat/webapps/stackexchange2twitter.war

/opt/tomcat/bin/catalina.sh start
cd /opt/tomcat/logs/

tail -f catalina.out
```