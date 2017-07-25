Information for deploying and configuring the CAE itself can be found here. (TBC)

## How to build this service
Building the service is just building a las2peer service. The [las2peer template project](https://github.com/rwth-acis/las2peer-Template-Project) and its wiki contain detailed information, but basically you should be able to clone the repository and execute a build using ant.

## How to set up the CAE
To set up your own CAE instance some work is required. This should give you an overview of the dependencies and preparatory steps. You can also use the [CAE Docker image](https://github.com/rwth-acis/CAE-DockerImage) to try out the CAE (currently under development).

### 1. Building the CAE services
Build the model persistence service and code generation service from source as described above. You can also download jar files from the GitHub releases, but building the current master branch is recommended.

### 2. Setting up a database
The model persistence service needs a database to store model data. JDBC is used for database connectivity and the .properties file contains the corresponding settings. By default it contains settings for a mysql database, just fill in the schema, user and password you want to use. To initialize your database for use with the model persistence service import the ModelPersistenceService_Database.sql file frome the database folder. By default the database name "commedit" is assumed.

### 3. The GitHub organization and the CAE Templates
The CAE uses GitHub organizations as a central place for its generated code's repositories. Create a GitHub organization and enter its name in the [code generation service's](https://github.com/rwth-acis/CAE-Code-Generation-Service) .properties file. Then fork the [CAE-Template repository](https://github.com/rwth-acis/CAE-Templates) to your organization. The default name is CAE-Templates, if you want to use another one, e.g. your own templates, change the name in the .properties file.

### 4. Setting up the ROLE-SDK
The CAE's frontend consists of widgets in a ROLE environment. To set up your own [ROLE-SDK](https://github.com/rwth-acis/ROLE-SDK) instance follow the information provided in their repository. You need maven to build the latest ROLE-SDK version, alternatively you can use a binary release provided by the ROLE project. (Please use the develop-noDUI branch for the moment.)
The CAE frontend uses three ROLE spaces, so go ahead and create them now. You will find direction how to do this in your browser if you open your ROLE installation, this is usually at [127.0.0.1:8073](127.0.0.1:8073). You can name the spaces however you like, but in general they will be called something like:
* CAEFrontend
* CAEMicroservice, and
* CAEApplication

In the next step you will add the necessary widgets for each space.

### 5. Setting up the CAE Frontend
This step consists of preparing the CAE frontend in the form of widgets for the ROLE instance you created. The CAE uses [SyncMeta](https://github.com/rwth-acis/syncmeta) widgets together with some additional widgets available at [CAE-Frontend](https://github.com/rwth-acis/CAE-Frontend). Please follow the instructions provided in the SyncMeta repository to build the widgets. For the additional widgets there are detailed instructions available in the widgets subdirectory of the CAE-Frontend repository, but the process is similar.
While ```grunt connect``` can be used to serve the widgets it is recommended to serve them together with the SyncMeta widgets with a webserver of your choice.
The widgets can than be added by using the little plus button in the widget list:

![Add button](http://i.imgur.com/jEy1ZfK.png)

In the modal enter the url to the xml file of the widget you want to add.
![Modal](http://i.imgur.com/LMtVzGW.png)

Lists of widgets needed for each space can be found [here](https://github.com/rwth-acis/CAE-Model-Persistence-Service/wiki/Standard-space-configurations).

It might be useful to check your browser's console for any errors that might occur due to misconfiguration, such as wrong paths. If that is the case, re-run the build scripts with the correct parameters or do a manual replacement and create an issue or, even better, a pull request if something is missing from the scripts.

Finally you need to import the respective metamodel for each space, according to its task. The metamodels can be found in the [CAE-Frontend repository](https://github.com/rwth-acis/CAE-Frontend/tree/master/metaModels). For loading them into the space, the import widget is used:

![Imgur](http://i.imgur.com/k7DBSHM.png)