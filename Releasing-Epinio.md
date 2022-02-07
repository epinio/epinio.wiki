# How to Release Epinio

First release `epinio/epinio`
* [ ] check CI is green in `epinio/epinio`
* [ ] push version tag (`vX.X.X`)
* [ ] wait for release, then edit/check release notes on Github

Now release both `epinio/helm-charts`
* [ ] look for updatecli PR, created by `epinio/epinio` release
* [ ] check that `version:` keys are incremented, manually change for major/minor releases
* [ ] check that `epinioChart:` in `chart/epinio-installer/values.yaml` is correct
* [ ] wait for chart CI to finish
* [ ] merge the PR
* [ ] manually trigger chart release

# How to use a new Installer

If the installer binary changed:

* [ ] push tag in `epinio/installer` repo
* [ ] wait for goreleaser to create a new Github release and more importantly a `epinio-installer-noassets` container image

Build container image with assets for the epinio-installer helm chart:

* [ ] Dockerfile needs modification if not using `epinio-installer-noassets:latest`
* [ ] manually trigger installer's image build in helm chart repo