# Demo DevOps Application
## Prerequisites
  git --version
  docker --version
  docker compose version

## Project Structure

 demo-devops-app/
├── app/
│   ├── Dockerfile
│   ├── main.py / index.js
│   └── requirements.txt / package.json
├── docker-compose.yml
├── .env.example
├── .github/
│   └── workflows/
│       └── ci.yml
└── README.md

##git clone <your-repo-url>
  cd demo-devops-app
  cp .env.example .env
  docker build -t demo-app ./app
  docker images

##docker images
docker run -d \
  --name demo-app-container \
  -p 3000:3000 \
  --env-file .env \
  demo-app

##CI Pipeline
  CI Pipeline

## workflow loction 
.github/workflows/ci.yml
  
## CI details
   When the CI Pipeline Runs
   The CI pipeline is automatically triggered when:
   Code is pushed to the main branch
   A pull request is created or updated (any branch)

## CI Job Details

  Runner: ubuntu-latest
  Job name: build
  Purpose: Validate Docker image builds successfully
  If the Docker build fails, the CI pipeline fails.

## docker cmd
   docker ps
   docker logs demo-app-container
   docker stop demo-app-container
   docker rm demo-app-container
   docker images
   docker rmi demo-app
 
