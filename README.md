# GitOPS_app

Source code and CI/CD pipeline for **vProfile**, a Java web application. Every pull request is tested and scanned. Every merge to `main` builds a Docker image and passes the new version to Argo CD through Git.

This is one of three repositories that make up a full GitOps pipeline:

| Repository | What it does |
|---|---|
| [GitOPS_infra](https://github.com/esteemyourself084-cloud/GitOPS_infra) | Builds the AWS network, EKS cluster and storage driver |
| **GitOPS_app** (this one) | Application code and the CI/CD pipeline |
| [GitOPS_helm](https://github.com/esteemyourself084-cloud/GitOPS_helm) | Helm chart that Argo CD deploys |

The application running on Amazon EKS after logging in:

![The vProfile welcome page, showing a profile and a feed of posts](docs/images/app-welcome.png)

## The pipeline

The workflow is in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

```mermaid
flowchart TD
    pr[Pull request to main] --> test[Maven build, tests and Checkstyle]
    test --> sonar[SonarQube scan]
    sonar --> gate{Quality gate}
    gate -->|pass| merge[Merge to main]
    gate -->|fail| fix[Fix and push again]
    merge --> image[Build Docker image]
    image --> ecr[Push to Amazon ECR]
    ecr --> helm[Update image tag in GitOPS_helm]
    helm --> argo[Argo CD deploys to EKS]
```

| Job | Runs on | What it does |
|---|---|---|
| `build-and-sonar` | Pull requests | Builds and tests with Java 21, runs Checkstyle and SonarQube, then checks the quality gate |
| `docker-build-push` | Pushes to `main` | Builds the image and pushes it to ECR, tagged with the commit ID and `latest` |
| `update-helm` | After the image is pushed | Writes the new image tag to the Helm repository |

A successful run after merging to `main`. `build-and-sonar` is skipped here because it already ran on the pull request:

![GitHub Actions run with docker-build-push and update-helm both successful](docs/images/pipeline-success.png)

The pipeline never connects to the cluster. Argo CD pulls the change from Git, so no cluster credentials are stored in GitHub.

## Built with

- **Application:** Java 21, Spring MVC 6, Spring Security, Spring Data JPA, Hibernate and JSP pages on Tomcat 10
- **Services it uses:** MySQL 8, Memcached and RabbitMQ
- **Build and quality:** Maven, JUnit, Checkstyle and SonarQube
- **Delivery:** Docker, GitHub Actions, Amazon ECR, Helm and Argo CD

The code also has Elasticsearch pages, but Elasticsearch is not part of this deployment.

## Files

```text
.github/workflows/ci.yml           CI/CD pipeline
Docker-files/app/multistage/       Dockerfile used by the pipeline
Docker-files/app/                  Dockerfile for a WAR you built yourself
Docker-files/db/                   MySQL image with starting data
Docker-files/web/                  Nginx reverse proxy (not used on EKS)
src/                               Application code and tests
sonar-project-properties           SonarQube settings
```

## Build it yourself

You need Java 21 and Maven, or just Docker.

```bash
# Build and run the tests. Creates target/vprofile-v2.war
mvn clean verify

# Build the same image as the pipeline
docker build -f Docker-files/app/multistage/Dockerfile -t vprofile-app .
```

The application expects MySQL, Memcached and RabbitMQ at the hostnames `vprodb`, `vprocache01` and `vpromq01`. The [Helm chart](https://github.com/esteemyourself084-cloud/GitOPS_helm) sets these up.

## Pipeline settings

Add these in the repository under **Settings > Secrets and variables > Actions**.

| Secret | Used for |
|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Pushing images to ECR |
| `SONAR_TOKEN` | SonarQube |
| `GITOPS_PAT` | GitHub token that can write to the Helm repository |
| `HELM_REPO_USER` | GitHub username for the Helm commit |

| Variable | Example |
|---|---|
| `AWS_REGION` | `us-east-1` |
| `ECR_REPOSITORY` | `vprofileappimg` |
| `HELM_REPO_NAME` | `GitOPS_helm` |
| `SONAR_HOST_URL` | Address of your SonarQube server |

## Possible improvements

- Replace the stored AWS keys with short-lived GitHub OIDC credentials
- Read database and RabbitMQ passwords from the environment instead of the properties file
- Scan the Docker image for vulnerabilities before pushing it
- Turn the JaCoCo plugin back on so SonarQube can show test coverage
- Send pipeline and deployment alerts to Slack

## Credits

The vProfile sample application comes from a DevOps course. This repository uses it to practise CI/CD and GitOps.
