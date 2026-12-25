# Jenkins – Beginner's Guide

## 1. What is Jenkins?

Jenkins is an open-source automation tool used in 
software development and DevOps.

It helps developers automatically build, test, 
and deploy applications.

Jenkins is commonly used to implement CI/CD 
(Continuous Integration and Continuous Delivery/Deployment).

## 2. Why is Jenkins used?

- Automate repetitive tasks.
- Automatically build applications.
- Run automated tests.
- Automate application deployment.
- Detect errors early in development.
- Reduce manual work and save time.

### Example

When a developer pushes code to GitHub, Jenkins can 
automatically:

1. Pull the latest code.
2. Install dependencies.
3. Build the application.
4. Run tests.
5. Deploy the application if the previous steps succeed.

## 3. What is a Jenkins Controller?

The Jenkins Controller is the main component of Jenkins.

It manages, schedules, and monitors tasks and 
assigns them to Jenkins Agents.

### Responsibilities

- Manage Jenkins configuration.
- Schedule jobs.
- Assign tasks to agents.
- Monitor task execution.
- Store build results.

## 4. What is a Jenkins Agent?

A Jenkins Agent is a machine or environment that 
executes tasks assigned by the Jenkins Controller.

Agents can run on physical machines, virtual machines, 
or Docker containers.

### Responsibilities

- Build applications.
- Execute commands.
- Run automated tests.
- Perform deployment tasks.

Controller → Assigns tasks
Agent → Executes tasks

## 5. What is a Jenkins Job?

A Jenkins Job is a configured unit of work that 
Jenkins executes.

### Examples

- Building a Node.js application.
- Running automated tests.
- Building a Docker image.
- Deploying an application.

A job can be triggered manually, on a schedule, 
or automatically when code is pushed to GitHub.

## 6. What is a Jenkins Pipeline?

A Jenkins Pipeline is a series of automated steps 
that define a software delivery workflow.

It is commonly defined in a file called a Jenkinsfile.

### Example Pipeline

Pull Code → Build → Test → Deploy

Each major phase in a pipeline is called a stage.

### Jenkins Job vs Jenkins Pipeline

| Jenkins Job | Jenkins Pipeline |
|-------------|------------------|
| A configured unit of work | A workflow containing multiple steps |
| Can perform individual tasks | Can automate the entire CI/CD process |
| Can be configured through Jenkins UI | Commonly defined in a Jenkinsfile |

A pipeline is also a type of Jenkins job.