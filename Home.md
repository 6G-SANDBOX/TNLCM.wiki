Trial Network Lifecycle Manager (TNLCM) is a tool designed to manage the lifecycle of trial networks. Developed in Python, it automates the creation, deployment, and management of temporary or test networks, streamlining the process of experimentation and validation in network development projects.

# :book: Table of Contents

- [Database Schema](https://github.com/6G-SANDBOX/TNLCM/wiki/Database-Schema)
- [How to deploy 6G-SANDBOX TOOLKIT in OpenNebula](https://github.com/6G-SANDBOX/TNLCM/wiki/How-to-deploy-6G%E2%80%90SANDBOX-TOOLKIT-in-OpenNebula)
- [How to use Mongo-Express](https://github.com/6G-SANDBOX/TNLCM/wiki/How-to-use-Mongo%E2%80%90Express)
- [How to use Swagger UI](https://github.com/6G-SANDBOX/TNLCM/wiki/How-to-use-Swagger-UI)
- [Trial Network Descriptor Guide](https://github.com/6G-SANDBOX/TNLCM/wiki/Trial-Network-Descriptor-Guide)
- [Workflow](https://github.com/6G-SANDBOX/TNLCM/wiki/Workflow)

# :open_file_folder: Project Structure

```
TNLCM/                       // main folder.
├─ .github/                  // folder contains files and templates for GitHub workflow automation.
├─ conf/                     // folder that handler the configuration files.
├─ core/                     // folder that the developed code is stored.
│  ├─ auth/                  // folder that handler the authentication of users who have access.
│  ├─ callback/              // folder that handler the callback received by Jenkins.
│  ├─ cli/                   // folder that handler the cli for run commands.
│  ├─ database/              // folder that handler the connection with MongoDB database using mongoengine.
│  ├─ exceptions/            // folder that handler the creation of custom exceptions.
│  ├─ jenkins/               // folder that handler the connection with Jenkins for tn deployment.
│  ├─ logs/                  // folder that handler the logs configuration.
│  ├─ mail/                  // folder that handler the configuration to use flask mail library.
│  ├─ models/                // folder that contains the database models.
│  ├─ repository/            // folder that handler the connection to any repository.
│  ├─ routes/                // folder that handler the API that is exposed.
│  ├─ sixg_library/          // folder that handler the connection to the 6G-Library repository.
│  ├─ sixg_sandbox_sites/    // folder that handler the connection to the 6G-Sandbox-Sites repository.
│  └─ utils/                 // folder that handler data conversions and storage in YAML, Markdown and JSON formats.
├─ docker/                   // folder containing Docker-related configuration and setup files.
├─ docs/                     // folder where all documentation is stored.
├─ scripts/                  // folder contains scripts for automated deployments.
│  ├─ deploy_vm.sh           // file to deploy TNLCM with its dependencies on a vm.
│  └─ deploy_docker.sh       // file to deploy TNLCM in docker with its dependencies.
├─ tn_template_lib/          // folder that trial network descriptors templates are stored.
├─ .dockerignore             // file specifying which files and directories to ignore in the Docker build context.
├─ .env.template             // file that contains placeholder environment variables for configuring the application.
├─ .gitignore                // file specifying intentionally untracked files to ignore.
├─ app.py                    // main file that starts TNLCM.
├─ CHANGELOG.md              // file containing the changes made in each release.
├─ docker-compose.yaml       // file for create database.
└─ pyproyect.toml            // file containing the libraries and their versions.
```
