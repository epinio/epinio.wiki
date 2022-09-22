# Releasing Epinio

Most of the process is automated with different tools but it still needs some manual triggers to continue.

## Draft Release

**Tools:** [releasedrafter](https://github.com/release-drafter/release-drafter)

Every push on the main branch will trigger the [release-drafter](https://github.com/epinio/epinio/blob/main/.github/workflows/release-drafter.yml) workflow.  
This will create/update a release draft with the changelog of all the merged PRs not released yet.

## Release

**Tools:** [goreleaser](https://goreleaser.com/), [updatecli](https://www.updatecli.io/)

The [release](https://github.com/epinio/epinio/blob/main/.github/workflows/release.yml) workflow is triggered when publishing a new release.  

The [goreleaser action](https://github.com/goreleaser/goreleaser-action) will prepare the assets specified in the [.goreleaser.yml](https://github.com/epinio/epinio/blob/main/.goreleaser.yml) file, such as the binaries, docker images and the Homebrew Formula.

Since the Homebrew Formula needs to be pushed to the [epinio/homebrew-tap](https://github.com/epinio/homebrew-tap), and the `GITHUB_TOKEN` is limited to the current repository (see [limitation](https://github.com/goreleaser/goreleaser-action#limitation)), a `Personal Access Token` with the `repo` permission is used, and it's stored in the secrets `COMMITTER_TOKEN` environment variable. You find detailed information on how to generate a `Personal Access Token` [here](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/).

### Helm charts

**Tools:** [chart-releaser](https://github.com/helm/chart-releaser)

After the `goreleaser` action is done, the [repository-dispatch](https://github.com/peter-evans/repository-dispatch) will take place. This action needs a Github token to dispatch this event (see [repository-dispatch token](https://github.com/peter-evans/repository-dispatch#token)) and a `Personal Access Token` stored in the `CHART_REPO_ACCESS_TOKEN` environment variable.  

This action will trigger the [updatecli](https://github.com/epinio/helm-charts/blob/main/.github/workflows/updatecli.yml) workflow in the [epinio/helm-charts](https://github.com/epinio/helm-charts) repository, with the `epinio-release` event containing the TAG of the release.  
The `updatecli` workflow will also open a PR with the update of the Epinio version in the Chart.yaml (see [updatecli.d/epinio.yaml](https://github.com/epinio/helm-charts/blob/main/updatecli/updatecli.d/epinio.yaml)).

After merging the PR, the [release](https://github.com/epinio/helm-charts/blob/main/.github/workflows/release.yml) workflow can be manually triggered. This will use the [chart-releaser-action](https://github.com/helm/chart-releaser-action) to publish the updated Helm chart.


### Homebrew Core

After the `helm-chart` action the [bump-homebrew-formula-action](https://github.com/mislav/bump-homebrew-formula-action) will run. This action will open a PR in the [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) repository, updating the version of the Formula with the latest Epinio version. Also this action will need a `Personal Access Token`, and the same `COMMITTER_TOKEN` is used.


### Docs

The `epinio/docs` is updated automatically with the [updatecli](https://github.com/epinio/docs/blob/main/.github/workflows/updatecli.yml) workflow, triggered by a release event and/or `cronjob`. This will use `updatecli` to check the latest version and eventually open a PR with it (see [installation](https://github.com/epinio/docs/blob/main/updatecli/updatecli.d/installation.yaml)).

If something goes wrong, you can still run the updatecli locally

Requirements
* [Updatecli](https://github.com/epinio/docs/blob/main/updatecli/updatecli.d/installation.yaml)
* [NodeJS](https://nodejs.org/en/download/)

```
export UPDATECLI_GITHUB_TOKEN=<your_github_token>
export UPDATECLI_GITHUB_ACTOR=<your_username>
# Go to doc directory
cd docs 
# Run Updatecli
updatecli apply --config updatecli/updatecli.d
```

