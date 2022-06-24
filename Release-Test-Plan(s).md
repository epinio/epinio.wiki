# Test Scenarios

The acceptance test "install" suite is used to test installation in different scenarios:  

| Name            | Client Platform       | Binary used  | Server Platform             | Install Test                   | Install Options           | Push Test | Push Options        |
| --------------- | --------------------- | ----------- | --------------------------- | ------------------------------ | ------------------------- | --------- | ------------------- |
|                 | _Github Actions Runner_ |           | _Kubernetes Cluster Provider_ | _Operator_                       |                  | _Developer_
| ✅[Config_test](https://github.com/epinio/epinio/actions/workflows/main.yml?query=event%3Aschedule)            | Linux                 | epinio-linux-amd64|[K3d](https://github.com/epinio/epinio/blob/main/acceptance/install/config_test.go)                         | Configfile Flag                | Magic DNS                 | Sample App   | Create, then push   |
| ✅[Scenario1](https://github.com/epinio/epinio/actions/workflows/gke-basic.yml)            | Linux                 | epinio-linux-amd64|[GKE](https://github.com/epinio/epinio/blob/main/acceptance/install/scenario1_test.go)                     | - | Default epinio CA </br> Custom DNS      | Sample App  | Zero Instances      |
| ✅[Scenario2](https://github.com/epinio/epinio/actions/workflows/gke.yml)            | Linux                 | epinio-linux-amd64|[GKE](https://github.com/epinio/epinio/blob/main/acceptance/install/scenario2_test.go)                     | Split Install for Cert Manager | Letsencrypt Staging CA <br/> Custom DNS      | Sample App  | Zero Instances      |
| ✅[Scenario3](https://github.com/epinio/epinio/actions/workflows/rke.yml)            | self-hosted linux               |epinio-linux-amd64|[RKE](https://github.com/epinio/epinio/blob/main/acceptance/install/scenario3_test.go)                       | MetalLb <br/> Split Install for Cert Manager | Private CA <br/> External Registry </br> Magic DNS | Sample App  | Create with Configuration + External Registry (docker hub)|
| ✅[Scenario4](https://github.com/epinio/epinio/actions/workflows/eks.yml) |MacOS (Intel x86_64)|epinio-darwin-amd64|[EKS](https://github.com/epinio/epinio/blob/main/acceptance/install/scenario4_test.go)                         | Nginx ingress | Default epinio CA <br/> Custom DNS <br/> S3 storage | Sample App | Env Vars            |
| ✅[Scenario5](https://github.com/epinio/epinio/actions/workflows/aks.yml)            |Windows (Intel x86_64)|epinio-windows-amd64.exe|[AKS](https://github.com/epinio/epinio/blob/main/acceptance/install/scenario5_test.go)                       | Split Install for Cert Manager | Letsencrypt Staging CA <br/> Custom DNS | Sample App  | - |
| ✅[Scenario6](https://github.com/epinio/epinio/actions/workflows/aks-basic.yml)            |Windows (Intel x86_64)|epinio-windows-amd64.exe|[AKS](https://github.com/epinio/epinio/blob/main/acceptance/install/scenario6_test.go)                       | - | Default epinio CA <br/> Custom DNS | Sample App  | - |
| ⚠️Scenario7 | Mac and/or Windows and/or Linux | Rancher Desktop                         | ?          |         ?     | Sample App | ?            |

#### Note: perhaps we could discuss auto-trigger of this tests as a condition to release. Open ticket for discussion [here](https://github.com/epinio/epinio/issues/1602)

### Manual tests

- Automation of installing and running Epinio on Rancher Desktop is not possible at the moment. So we should each (minor) release install Epinio once on Rancher Desktop and push the sample app.

# Draft

## Aspects to test

These are not the plans, just the notes of different things to make sure are covered in the plans.

*Installation*
- Installation process on multiple CSPs:
- - [ ] Amazon EKS
- - [ ] Azure AKS
- - [ ] Google GKE
- Installation process on Rancher K8s distros:
- - [ ] RKE
- - [ ] Rancher Desktop (which is k3s)
- - [ ] Minikube
- - [ ] K3d (already well tested through CI)
- Two step installation process (epinio install-traefik, put IP in DNS, epinio install)
- Installation with --loadbalancer-ip (if added to beta), instead of two step install where possible

*Languages to explicitly test*
- [ ] Java (via source, not JAR)
- [ ] Javascript 
- - [ ] Node
- - [ ] Webpack
- [ ] Python (might require custom builder image: https://github.com/epinio/epinio/blob/ee274aa256bb4403f0579be818a4ba14d4e30f2b/docs/custom-python-builder.md)
- [ ] php
- [ ] Nginx

*Developer Workflows*

- Push without create 
- Create then push
- Create with configuration
- Add configuration to application without instances
- Add environment variables to application without instances




To be continued (I ran out of time), feel free to add

## Notes on Matrix

We can keep the test matrix smaller by not testing languages and services on all platforms. If a language feature works on one platform, it should work on all others. If not it's most likely a bug in the language's buildpack.

So we could test the developer workflows on pairs like this:

- - [ ] Amazon EKS, two step install, Java, buildpack environment variables
- - [ ] Azure AKS, Javascript, custom configuration
- - [ ] Google GKE, Golang
- - [ ] RKE, specified IP, Nginx, 
- - [ ] Rancher Desktop (which is k3s), php, mysql from minibroker
- - [ ] Minikube, python with self-built custom builder

This is implemented by the [test scenarios](#test-scenarios).