Build and Deploy instructions

## Initial Setup
- [Deployment on Ubuntu](https://github.com/eugenp/REST/wiki/Deployment-on-Ubuntu)
- [Setup Maven](https://github.com/eugenp/REST/wiki/Setup:-Maven)
- [Setup Tomcat](https://github.com/eugenp/REST/wiki/Setup:-Tomcat)
- [Setup MySQL](https://github.com/eugenp/stackexchange2twitter/wiki/Setup:-MySQL)


```
USER=ubuntu
sudo mkdir -p /var/log/stackexchange/
sudo chown -Rf $USER:$USER /var/log/stackexchange/

sudo mkdir -p /opt/stack/
sudo chown -Rf $USER:$USER /opt/stack/
touch /opt/stack/twitter.properties
echo "TODO: fill in this properties file with the right credentials for the twitter apps"
```

## Initializing Repo
```
mkdir -p /opt/git/
cd /opt/git/
git clone https://github.com/eugenp/stackexchange2twitter.git
git clone https://github.com/eugenp/java-stackexchange.git
```


## Further Configuration
`s3cmd --configure`
// configure access to S3
- add cron for DB backup: 
```
crontab -e
0 0,4,8,12,16,20 * * * /opt/git/stackexchange2twitter/src/main/resources/backup.sh
```



##  Basic Build - **small** instance
```
rm -rf /opt/git/java-stackexchange/target/
cd /opt/git/java-stackexchange/
git pull
/opt/maven/bin/mvn clean install -Dmaven.test.skip=true

rm -rf /opt/git/stackexchange2twitter/target
cd /opt/git/stackexchange2twitter/
git pull
/opt/maven/bin/mvn clean install -Dmaven.test.skip=true

echo "Done"
echo "Cleanup"

export JAVA_OPTS="-Xmx1024m -XX:MaxPermSize=256m"
export JAVA_OPTIONS="-Xmx1024m -XX:MaxPermSize=256m"
export CATALINA_OPTS="-Xmx1024m -XX:MaxPermSize=256m"

/opt/tomcat/bin/catalina.sh stop
sleep 2
ps xu | awk '/[t]omcat/{print $2}' | xargs kill -9
echo "" > /opt/tomcat/logs/catalina.out
echo "" > /var/log/stackexchange/stack.log

/opt/tomcat/bin/catalina.sh stop
sleep 1

rm -rf /opt/tomcat/webapps/stackexchange2twitter.war
rm -rf /opt/tomcat/webapps/stackexchange2twitter
rm -rf /opt/tomcat/work/Catalina/localhost/stackexchange2twitter/

echo "" > /opt/tomcat/logs/catalina.out

cp /opt/git/stackexchange2twitter/target/stackexchange2twitter-0.5.0-SNAPSHOT.war /opt/tomcat/webapps/stackexchange2twitter.war

/opt/tomcat/bin/catalina.sh start
tail -f /opt/tomcat/logs/catalina.out
```

##  Basic Build - micro instance
```
rm -rf /opt/git/java-stackexchange/target/
cd /opt/git/java-stackexchange/
git pull
/opt/maven/bin/mvn clean install -Dmaven.test.skip=true

rm -rf /opt/git/stackexchange2twitter/target
cd /opt/git/stackexchange2twitter/
git pull
/opt/maven/bin/mvn clean install -Dmaven.test.skip=true

echo "Done"
echo "Cleanup"

export JAVA_OPTS="-Xmx500m"
export JAVA_OPTIONS="-Xms500m"
export CATALINA_OPTS="-Xms500m"

/opt/tomcat/bin/catalina.sh stop
sleep 2
ps xu | awk '/[t]omcat/{print $2}' | xargs kill -9

echo "" > /opt/tomcat/logs/catalina.out
echo "" > /var/log/stackexchange/stack.log

/opt/tomcat/bin/catalina.sh stop
sleep 1

rm -rf /opt/tomcat/webapps/stackexchange2twitter.war
rm -rf /opt/tomcat/webapps/stackexchange2twitter
rm -rf /opt/tomcat/work/Catalina/localhost/stackexchange2twitter/

echo "" > /opt/tomcat/logs/catalina.out

cp /opt/git/stackexchange2twitter/target/stackexchange2twitter-0.5.0-SNAPSHOT.war /opt/tomcat/webapps/stackexchange2twitter.war

/opt/tomcat/bin/catalina.sh start
tail -f /opt/tomcat/logs/catalina.out
```