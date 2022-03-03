# How to Release Epinio

First release `epinio/epinio`
* [ ] check CI is green in `epinio/epinio`
* [ ] Select the Draft release [here](https://github.com/epinio/epinio/releases), edit it to publish
* [ ] wait for release, then edit/check release notes on Github

Now release both `epinio/helm-charts`
* [ ] look for updatecli PR, created by `epinio/epinio` release
* [ ] check that `version:` keys are incremented, manually change for major/minor releases
* [ ] wait for chart CI to finish
* [ ] merge the PR
* [ ] manually trigger chart release