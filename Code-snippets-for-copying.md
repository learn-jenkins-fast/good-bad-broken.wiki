# Lab 1:

setx JENKINS_HOME C:\jenkins_home

echo %JENKINS_HOME% 

java –jar jenkins.war 

http://loclahost:8080/jenkins

# Lab 2:

JDK 8

C:\Program Files\Java\jdk1.8.0_NN (Fill out the NN part on your own)

Maven 3.3.9 

xcopy /S /Y c:\setup\simple-app\\* %WORKSPACE%\\*

target/surefire-reports/*.xml 

# Lab 3:

C:\Setup\git\cuctest

H/5 * * * * 

target/surefire-reports/*.xml 

Stepdefs.java 

# Lab 4:


Username: 		admin
Password: 		secret
Confirm Password: 	secret
Full Name: 		Jenkins User
E-mail address: 		jenkins.user@example.com

Username: 		ouser
Password: 		secret		
Confirm Password: 	secret
Full Name: 		Ordinary User
E-mail address: 		ordinary.user@example.com

# Lab 5:

-	echo %target%
-	echo %releaseenv%

# Lab 6:

xcopy /S /Y c:\setup\simple-app\\* %WORKSPACE%\\*

clean install pmd:pmd findbugs:findbugs checkstyle:checkstyle

(Adding **site **at the end of the above may cause an issue due to a recent update)

clean install pmd:pmd findbugs:findbugs checkstyle:checkstyle **site**

# Lab 7:

java -jar jenkins.war

C:\PF\JenkinsNode1

C:\Setup\git\cuctest

# Lab 8:

C:\Program Files\nodejs

node --version
bower --version

**(Note that the bower command may give a warning)**


var console=require('console');

console.log(process.env.BUILD_NUMBER);

console.log('current directory' + process.cwd());

Lab 9 is optional

Lab 10:

C:\Setup\git\course-pipeline

Lab 11:

http://yourHostName:8080/jenkins

C:\Setup\git\course-jpa

TestApp-build-jsf, TestApp-build-web

C:\Setup\git\course-jsf

C:\Setup\git\course-web

clean install 

TestApp-deploy-web

C:\Setup\git\course-jsf

compiler:testCompile failsafe:integration-test 

C:\Setup\git\course-web

copy %WORKSPACE%\com.example\course-jsf\0.0.1-SNAPSHOT\course-jsf-0.0.1-SNAPSHOT.war "C:\Program Files\Apache Software Foundation\Tomcat 8.5\webapps\course-jsf.war"

copy %WORKSPACE%\com.example\course-web\0.0.1-SNAPSHOT\course-web-0.0.1-SNAPSHOT.war "C:\Program Files\Apache Software Foundation\Tomcat 8.5\webapps\course-web.war"
