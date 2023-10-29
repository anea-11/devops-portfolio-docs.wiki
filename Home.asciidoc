# Introduction

This wiki documents projects and infrastructure that I've set up to learn and train DevOps technologies and practices.

1. Infrastructure provisioning with terraform
* https://github.com/anea-11/infra-provisioning
2. Configuring infrastructure and automating deployment tasks with ansible
* https://github.com/anea-11/infra-config
3. **Encoding-app** - application which consists of 2 services
* **encoder service** - https://github.com/anea-11/x265: I forked _x265_ video encoder, containerized it and utilized as a backend service for encoding-app
* **frontend service** - https://github.com/anea-11/frontend-demo: containerized service, based on nginx docker image, forwards requests to the encoding service; please forgive the simplicity of the webpage, I'm not a web dev and I just needed something that runs
4. Jenkins shared library for CI/CD pipelines: 
* https://github.com/anea-11/jenkins-utils
5. TODO: google-online-boutique
