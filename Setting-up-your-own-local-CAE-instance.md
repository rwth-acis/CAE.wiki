Note: This wiki page is still work in progress.

This setup guide for a local CAE instance is written in the perspective of a windows user.
If you are using a different OS, then some things might be a little bit different for you.

# Overview

The full CAE consists of the following docker images:

- [y-websockets-service](https://hub.docker.com/r/rwthacis/y-websockets-server)
- [mysql](https://hub.docker.com/_/mysql)
- [cae-jenkins](https://hub.docker.com/repository/docker/rwthacis/cae-jenkins)
- [cae-code-generation-service](https://hub.docker.com/r/rwthacis/cae-code-generation-service)
- [cae-model-persistence-service](https://hub.docker.com/r/rwthacis/cae-model-persistence-service)
- [cae-frontend](https://hub.docker.com/r/rwthacis/cae-frontend)
- [cae-deployment](https://hub.docker.com/r/rwthacis/cae-deployment)

## y-websockets-service

Needed for Yjs which is used by the CAE-Frontend for the shared modeling.
You can start the container with the following command:
```
docker run --name "yjs" -p 1234:1234 rwthacis/y-websockets-server
```
After that Yjs is accessible at http://localhost:1234.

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
TODO
```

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
