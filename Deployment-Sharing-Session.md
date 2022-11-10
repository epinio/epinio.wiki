Deployment Sharing Session are specific Epinio session where someone share its screen while that person tries to install a specific Application and we discuss together how the User experience was and how it could have been improved.

## 2022-11-10

We tried to deploy [postfacto](https://github.com/pivotal/postfacto)

### Postfacto

Postfacto is a rails application that relies on a Mysql database.
The Postfacto repository contains both the API and the frontend application which are located in sub directories.
We decided to try the API.

The GitHub form was very smooth. One downside was the field to specify the repository owner is labeled "user/organization", and instinctively we interpreted as "owner/repository".
Then we easily navigate through the form.
Unfortunately Buildpack wasn't able to detect sub directory project and we couldn't specify which directory map to which application from the UI so we decided to switch to the command line

```
git clone https://github.com/pivotal/postfacto.git
cd postfacto/api
epinio push --path . --name postfacto
```

Due to the outdated Ruby dependencies, the epinio command failed and buildpack complained that the Ruby version specified in the Gemfile.lock (2.7.3) wasn't supported anymore.

So we had to specify the environment variable "BP_MRI_VERSION=2.7.5"
```
epinio push --path . --name postfacto --env "BP_MRI_VERSION=2.7.5" --env "RAILS_ENV=development"
```
Overriding the ruby version solved it but then we struggle with the following error, but none of us are familiar with Rails so we decided to stop the experiment but I would expected that we need to specify the command to run in a Procfile

```
🕞  [stage-workspace-postfa-dd1ec4663245fa2501b38662f3ff7a8c2bdvmwkt] buildpack   Executing build process
🕞  [stage-workspace-postfa-dd1ec4663245fa2501b38662f3ff7a8c2bdvmwkt] buildpack     Running 'bundle exec rails assets:precompile assets:clean'
🕞  [stage-workspace-postfa-dd1ec4663245fa2501b38662f3ff7a8c2bdvmwkt] buildpack       rails aborted!
🕞  [stage-workspace-postfa-dd1ec4663245fa2501b38662f3ff7a8c2bdvmwkt] buildpack       ActiveRecord::AdapterNotSpecified: The `production` database is not configured for the `production` environment.
```

## 2022-10-26
We try to deploy this  [VotingApp](https://gitlab.com/voting-application) used as example by acorn [here](https://acorn.io/deploying-the-voting-app-with-acorn/)
We focused only in the `worker` repo

### Voting App
1. Need permissions for Gitlab to clone; then `git clone git@gitlab.com:voting-application/worker.git`
2. We tried to deploy the `go` directory
3. Attempting to deploy as it is brought this error:
```
🕞  [stage-workspace-vote-g-b1a9d466777e783ad98abca7fef9128491dtv7rt] buildpack ERROR: failed to export: default process type 'web' not present in list [worker] 
```
4. Created `Proc` file with `web: worker` and worked but found later this second error:
```
🕞  [rvote-go-app-2-7d6cabcc7d9f5ced549f4ed55837ec4e075d4a2f-7cktgts] rvote-go-app-2-7d6cabcc7d9f5ced549f4ed55837ec4e075d4a2f Waiting for Redis dial tcp: lookup redis on 10.43.0.10:53: no such host 
```
5. Updated `Redis` address `main.go` with
`x48fe64940d55cc02a2129d72b4e0-redis-master.workspace.svc.cluster.local`  
Got 1 time error (ok after retrying):
```
  error pushing app to server: can't deploy app: Internal Server Error: Get "https://objects.githubusercontent.com/github-production-release-asset-2e65be/424524901/6349ae9d-791d-452c-8242-30d9a3a6f796?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20221027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20221027T131631Z&X-Amz-Expires=300&X-Amz-Signature=fee2d1f9bc264f7942ef55348eb5a6808443b4e20c94072369c6a4dd9468c99f&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=424524901&response-content-disposition=attachment%3B%20filename%3Depinio-application-0.1.22.tgz&response-content-type=application%2Foctet-stream": EOF
```
6. After we got `Authentication required` error and run out of time:
```
🕞  [rvote-go-app-3-103cd7e5d959868dfc3419adaf3146d5edeaf2e1-bdglchh] rvote-go-app-3-103cd7e5d959868dfc3419adaf3146d5edeaf2e1 Waiting for Redis NOAUTH Authentication required. 
```

### Takeaway 
Perhaps we could create a manifest file that could read the custom service needed and deploy it automatically.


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
