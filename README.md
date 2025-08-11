# oddball-code-challenge-repo-1754946012862

# Coding Challenge

## Problem Description
You are tasked with creating a CI/CD pipeline for a simple web application hosted on AWS using GitHub Actions. The application consists of a basic Node.js server that serves a static HTML page. Your goal is to automate the deployment of this application to an AWS environment using Docker containers, ECS, and Terraform. Additionally, you need to create an Ansible playbook to configure the server after deployment. 

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Builds the Docker image for the Node.js application.
   - Pushes the Docker image to Amazon ECR.
   - Deploys the Docker container to ECS.

2. **Infrastructure as Code**: Write a Terraform script to:
   - Set up an ECS cluster.
   - Create a task definition for the Node.js application.
   - Configure the necessary IAM roles and policies.
   - Create a load balancer to route traffic to the ECS service.

3. **Configuration Management**: Develop an Ansible playbook that:
   - Installs necessary packages on the EC2 instances.
   - Configures the firewall rules.

4. **Documentation**: Include comments and documentation within your code to explain your setup and any important decisions made.

## Technical Specifications
- Language: JavaScript (Node.js) for the application
- CI/CD Tool: GitHub Actions
- Containerization: Docker
- Cloud Provider: AWS (ECS, ECR, EC2)
- Infrastructure as Code: Terraform
- Configuration Management: Ansible

### Starter Code Files

#### 1. `app.js`
```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/', (req, res) => {
    res.send('Hello, World!');
});

app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```

#### 2. `Dockerfile`
```dockerfile
# Use the official Node.js image.
FROM node:14

# Set the working directory.
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies.
RUN npm install

# Copy the rest of the application code.
COPY . .

# Expose the port the app runs on
EXPOSE 3000

# Run the application
CMD ["node", "app.js"]
```

#### 3. `terraform/main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                   = "my-task"
  network_mode             = "bridge"
  requires_compatibilities = ["EC2"]

  container_definitions = jsonencode([{
    name      = "my-app"
    image     = "<ECR_IMAGE_URL>"
    memory    = 512
    cpu       = 256
    essential = true
    portMappings = [{
      containerPort = 3000
      hostPort      = 3000
      protocol      = "tcp"
    }]
  }])
}
```

#### 4. `ansible/playbook.yml`
```yaml
---
- hosts: all
  become: yes
  tasks:
    - name: Install Node.js
      apt:
        name: nodejs
        state: present

    - name: Install npm
      apt:
        name: npm
        state: present

    - name: Configure firewall
      ufw:
        rule: allow
        name: 'Open Node.js Port'
        port: '3000'
```

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline work as expected? Are all components integrated correctly?
- **Code Quality**: Is the code clean, well-structured, and commented?
- **Infrastructure**: Is the Terraform setup correctly defining the necessary AWS resources?
- **Configuration Management**: Does the Ansible playbook effectively configure the EC2 instances?
- **Documentation**: Is it clear and informative?

## Submission Instructions
1. Fork the provided repository on GitHub.
2. Implement the required features in the starter code files.
3. Ensure that your code is free of bugs and runs correctly.
4. Document any assumptions or dependencies in a README file.
5. Submit a pull request to the original repository with your changes and a description of your implementation. 

Good luck!