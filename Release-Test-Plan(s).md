# Draft

## Test Scenarios

| Name            | Client Platform       | Server Platform             | Install Test                   | Install Options           | Push Test | Push Options        |
| --------------- | --------------------- | --------------------------- | ------------------------------ | ------------------------- | --------- | ------------------- |
|                 | _Github Actions Runner_ | _Kubernetes Cluster Provider_ | _Operator_                       |                  | _Developer_
| ConfigFile            | Linux                 | K3d                         | Configfile Flag                | Magic DNS                 | PHP App   | Create, then push   |
| SplitTraefik            | Linux                 | Rancher                     | Split Install for Traefik      | Magic DNS                 | Node App  | Zero Instances      |
| JavaAppWithService            | Windows               | Azure                       | Split Install for Cert Manager | Private CA, Custom Domain | Java App  | Create with Service |
| RailsAppWithEnv | Macos                 | AWS                         | Loadbalancer IP Flag           | Custom Domain             | Rails App | Env Vars            |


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
- Create with services
- Add service to application without instances
- Add environment variables to application without instances



To be continued (I ran out of time), feel free to add

## Notes on Matrix

We can keep the test matrix smaller by not testing languages and services on all platforms. If a language feature works on one platform, it should work on all others. If not it's most likely a bug in the language's buildpack.

So we could test the developer workflows on pairs like this:

- - [ ] Amazon EKS, two step install, Java, buildpack environment variables
- - [ ] Azure AKS, Javascript, custom service
- - [ ] Google GKE, Golang
- - [ ] RKE, specified IP, Nginx, 
- - [ ] Rancher Desktop (which is k3s), php, mysql from minibroker
- - [ ] Minikube, python with self-built custom builder
