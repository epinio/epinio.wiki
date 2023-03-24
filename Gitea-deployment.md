One of our lighthouse goal was to deploy a "complex" Go application.

We have choosen [Gitea](https://github.com/go-gitea/gitea), since it has the backend written in Go and a Javascript frontend. It also needs a MySQL database.

The first attempt was just trying to deploying it without any further intervention. The build seemed to be fine, but actually it was missing completely the frontend.

Checking about this in the Paketo Slack channel it seems that the Go buildpack is not supporting javascript frontends.

https://paketobuildpacks.slack.com/archives/CULAS8ACD/p1679324126653309?thread_ts=1679323638.153079&cid=CULAS8ACD

The are advising to use a set of buildpacks to build the frontend and the backend.

I tried to create a custom 