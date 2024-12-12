# CI/CD

![image](https://github.com/user-attachments/assets/6b935bb0-ab44-4f0a-a5cb-95649cd027e8)


## Continuous Integration (CI)

This is a sofware development practice in which members of a team integrate their work frequently, at least daily, leading to multiple integrations per day.

![image](https://github.com/user-attachments/assets/db23f786-72b8-4a57-a498-35470e606bc7)

![image](https://github.com/user-attachments/assets/1509d299-6720-4d1a-b112-e2cd53156fb9)

![image](https://github.com/user-attachments/assets/9c04287e-785b-4975-8b1f-f5a4a4cf638d)

![image](https://github.com/user-attachments/assets/130a1b1a-9d37-43cb-ae2b-9c5a68d383ad)

## Continuous Delivry (CD)

This is a software development discipline where software is build in a manner that allows for deploying to customers at any time.

![image](https://github.com/user-attachments/assets/8457512c-a3eb-47b9-870d-f532dde7c1bc)

## Continuous Deployment


This extends Continuous Delivery by automating the deployment process so that code is automatically deployed to production after it passes automated testing

![image](https://github.com/user-attachments/assets/a9ab3e6c-1a28-4d41-b26a-9269d3b0de2a)


About the difference between **continuous integration** is small integration steps, very frequent code commits.

**Continuous delivery** is we are continually delivering code that is a candidate to be pushed to production.

**Continuous deploymen**t is we are continually deploying the code to production systems in an automated fashion.

This is a wonderful, wondurful way to deliver software.

It makes everything very easy for the parties involved.

# What is a Job?

## Jobs in Jenkins

## What is a Build?

A build is the result of a single execution of a project

![image](https://github.com/user-attachments/assets/cd80cf0f-d531-4b68-9254-e835a9fa6a27)

## Build Steps

A single task within a project

![image](https://github.com/user-attachments/assets/03b4e79d-632e-4ad9-9dfb-4a541953b8bc)


## Build Triggers

A criteria for starting a new pipeline run or build

![image](https://github.com/user-attachments/assets/3872db7c-2c7e-4301-bb6c-37ee6998a5a3)

## Artifacts and Repositories

This refers to immutable files that are generated during a build or a pipeline run. These are archived on the Jenkins master for later retrieval.

A single build can have multiple artifacts associated with it. These can include jar files, war files, configuration files, and other generated assets.

Artifacts are maintained in a repository. This can be on the Jenkins master or in a Source Control Manager (SCM).

Repositories hold items that need to be retrieved. These items can include source code artifacts and configuration files.


## Build Tools

This are the software that actually performs the build portion of the pipeline.

Build tools can include Maven, Ant, and shell scripting.

Configuration varies by build tool, but the processes are similar:
1. Start Jenkins and install required plugins.
2. Perform global configuration steps.
3. Create a Job / Pipeline that utilizes the build tool
3. Update the tools configuration files: POM, XML, .config etc.


# Source Control

## Source Code Manger (SCM)

A Source Code Manager (SCM) is software that is used to tract changes in code.

Changes in code, revisions, are timestamped and include the identity of the person that made the change.

Changes can be tracked or rolled back as needed. Version of the code can be compared, stored, and merged with other versions.

Some examples are Git, Subversion, Mercurial, and Perforce.

Cloud based SCM's such as Git-Hub or Gitlab can be leveraged as offsite repositories for code.

Jenkins changelogs are used for tracking changes in builds.

## Hangling Code from Source Control

![image](https://github.com/user-attachments/assets/312b25ba-5be1-47d2-b7fd-b32680eb1be8)

![image](https://github.com/user-attachments/assets/91e44f9d-4e90-4b7e-9431-b5c4b84e760a)

![image](https://github.com/user-attachments/assets/31f6d2c3-fa51-4148-bf42-5ac2527ccaa9)

## Checking in Code to Source Control

Checking in code is the process of pushing changes to a repository.

Checking in code is the same as a code commit.

As part of the CI methodology, code should be checked in often.

All code commits should have a descriptive message that indicates what changes the commit includes.



