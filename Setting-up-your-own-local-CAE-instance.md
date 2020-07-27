Note: This wiki page is still work in progress.

**Important**: This setup guide for a local CAE instance is written in the perspective of a windows user.
If you are using a different OS, then some things might be a little different for you.
Please also note, that some commands contain "^" as a "line-break" which allows for better readability. If you just copy and paste the command, then it will not work. But when you create a .cmd file and copy the command to that file, then running the .cmd file works!

# Overview

The full CAE consists of the following docker images:

- [y-websockets-service](https://hub.docker.com/r/rwthacis/y-websockets-server)
- [mysql](https://hub.docker.com/_/mysql)
- [cae-jenkins](https://hub.docker.com/repository/docker/rwthacis/cae-jenkins)
- [cae-code-generation-service](https://hub.docker.com/r/rwthacis/cae-code-generation-service)
- [cae-model-persistence-service](https://hub.docker.com/r/rwthacis/cae-model-persistence-service)
- [cae-frontend](https://hub.docker.com/r/rwthacis/cae-frontend)
- [cae-deployment](https://hub.docker.com/r/rwthacis/cae-deployment)

In the following, we want to describe how you can start these containers for local development.

## y-websockets-service

Needed for Yjs which is used by the CAE-Frontend for the shared modeling.
You can start the container with the following command:
```
docker run --name "yjs" -p 1234:1234 rwthacis/y-websockets-server
```
After that Yjs is accessible at http://localhost:1234.
To enable logging, you can add -e DEBUG="y*,-y:connector-message" to the command. Fore more information on logging, see [y-websockets-server](https://github.com/y-js/y-websockets-server).

## mysql

For persisting models the CAE uses a MySQL database.
You can start the container with the following command:
```
docker run --name "mysql" -p 3306:3306 -e MYSQL_ROOT_PASSWORD="<password>" -e MYSQL_DATABASE="commedit" mysql --character-set-server=utf8mb4 --character_set_filesystem=utf8 --collation-server=utf8mb4_unicode_ci --init-connect="SET NAMES utf8" --init_connect="SET collation_connection = utf8_general_ci" --skip-character-set-client-handshake --default-authentication-plugin=mysql_native_password
```

Note, that you have to select a password and replace the placeholder with it.
After running the command, the MySQL database should be available at http://localhost:3306.

## cae-jenkins

Jenkins is used for two jobs. The "Build-Job" gets the content of the temporary deployment repository and builds the microservices. The "Docker-Job" then starts a docker container by using the cae-deployment image.

To start a local Jenkins instance, you can use the following command:
```
docker run --name "jenkins"^
           -v //var/run/docker.sock:/var/run/docker.sock^
           -p 8093:8083^
           -p 8092:8082^
           -p 8098:8088^
           -p 8097:8087^
           -e JENKINS_URL="http://localhost:8080"^
           -e TEMP_DEPLOYMENT_REPO="https://github.com/<Org>/CAE-Deployment-Temp"^
           -e DEPLOYMENT_URL="http://localhost:8087"^
           -e HOST_IP="127.0.0.1"^
           -e JENKINS_OPTS="--httpPort=8082"^
           rwthacis/cae-jenkins
```
Our Jenkins is running on port 8080 (inside the docker container), but you can access it via http://localhost:8092.
Visit this site for an initial setup. Enter the initial admin password, you can get this when the container is starting (from the log) or by reading out the content of the file /var/jenkins_home/secrets/initialAdminPassword (in the docker container).
After entering the password, select "Select plugins to install", then "None" and "Install". After that, click "Skip and continue as admin". Then you can click on "Save and Finish".
Now you should see both the Build-Job as well as the Docker-Job.

Now, enable "Allow anonymous read access" under Manage Jenkins > Configure Global Security > Authorization.

TODO

## cae-code-generation-service

The Code Generation Service is used for the generation of the source code for the components.
You can start the container with the following command:
```
docker run --name "code-gen-service" --link jenkins:jenkins -e HTTP_PORT="8080" -e HTTPS_PORT="8443" -e LAS2PEER_PORT="9011" -e SERVICE_PASSPHRASE="someNewPass" -e GIT_USER="<GitUsername>" -e GIT_PASSWORD="<GitPassword>" -e GIT_USER_MAIL="<GitUserMail>" -e GIT_ORGANIZATION="<GitOrgName>" -e TEMPLATE_REPOSITORY="CAE-Templates" -e DEPLOYMENT_REPO="CAE-Deployment-Temp" -e JENKINS_URL="http://jenkins:8080/" -e JENKINS_JOB_TOKEN="<JenkinsJobToken>" -p 8080:8080 -p 8443:8443 -p 9011:9011 rwthacis/cae-code-generation-service
```
There are several placeholders here, that you have to edit.
The GitUsername and GitPassword should belong to a GitHub account which will be used to create new commits.
Therefore, also a GitUserMail is required, which will be used for the commits.
Then the GitOrgName must be the name of a GitHub organization which will be used to store the source code of the components.

## cae-model-persistence-service

TODO

## cae-frontend

TODO
