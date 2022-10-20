Deployment Sharing Session are specific Epinio session where someone share its screen while try to install a specific Application and we discuss together how the User experience was and how it could have been improved.

## 2022-10-20
Before going with a new application, we first went back on the previous experiment to deploy mirrorbits.
Last week we faced two issues
### Mirrorbits

#### 1. Wrong command:

When running `epinio push --name mirrorbits`, the deployment failed because buildpack couldn't detect the command to execute.
We solved this by creating a file named `Procfile` with the following content 
```
web: mirrorbits daemon --config mirrorbits.conf
```
A proposed documentation update has been done [here](https://github.com/epinio/docs/pull/186/)

#### 2. Wrong configuration file
Mirrorbits needs a configuration to work. While we had it locally in our git repository, we needed a extra step to provide it 
to Epinio. We've managed it by running ` epinio push --name mirrorbits --env BP_KEEP_FILES="mirrorbits.conf"`

### Geekos
For the second application, we were interested to test an application using an external service such as a database.
We decided to pick https://github.com/SUSE/geekos-backend as it's a Rails application using Mongodb

Deploying a Mongodb instance was a breeze even thought we deploy the latest version of Mongo instead of the one specified in Geekos requirements.

Trying to push the code of the geekos-backend it failed for a missing configuration key:

```
Figaro::MissingKeys: Missing required configuration keys: ["geekos_mongodb_server"] 
```

We tried to push again the application specifying the environment variable as the internal MongoDB service host

```
epinio push --name geekos --env geekos_mongodb_server=xe96f583337c6c3d229e9230eb0dd-mongodb.workspace.svc.cluster.local
```

this failed again for a different reason:

```
Sprockets::FileNotFound: couldn't find file 'graphiql/rails/application.css'
```

This seems an issue related for some files that is not kept during the build. We tried providing the `BP_KEEP_FILES` env var but it didn't worked.

## 2022-10-13
### Mirrorbits
  * Application: [Mirrorbits](https://github.com/etix/mirrorbits)
  * Outcome:
    * [epinio/epinio#1792](https://github.com/epinio/epinio/issues/1792)
    * [epinio/epinio#1791](https://github.com/epinio/epinio/issues/1791)
    * [epinio/docs#183](https://github.com/epinio/docs/issues/183)
   


B
