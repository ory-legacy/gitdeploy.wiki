# GitDeploy One Pager

## Background
Gitdeploy aims to make cloud computing easier for every developer and product manager. We started out with a simple question: "How can I go from my development environment directly to a runtime in the cloud?"  **How can I go from my development environment directly to a live test environment in the cloud?** **Even in today's age of automation, this "going live" or deployment process is too complicated.** **It really should be as simple as pushing a button to see the application work." **No more worrying about spinning up instances in the cloud with databases and resources and the high expenses associated with that. No more dealing with shutting things down after the fact. We want simplicity and true automation. Gitdeploy creates a time-bounded cloud environment for each application that shuts down and disappears when I am done.** In the age of automation, the deployment process was too complicated and cumbersome. We wanted to push a button and see the application work. Spinning up an instance in the cloud with a database and other resources can also be expensive. And then it also has to be shut down.  GitDeploy creates a time bounded cloud environment for each app. When the time expires, the instance disappears.

## Product Description
Gitdeploy is a software system that takes a Git repository and provisions the app into a time bounded cloud environment. Using a <NAME>.YML configuration, GitDeploy sets up the resources required to execute an application. The runtime environment is time bounded meaning that an application only exists for a limited amount of time as set by the creator. The maximum time limit is 59 minutes.  There are certain limits placed on resources for the free version.  In the paid cloud version, the creator can use the available cloud resources. At present Gitdeploy does not support resources but is aiming to roll out support for common databases like Postgres DB, MongoDB, MySQL and others in the upcoming weeks.  Gitdeploy aims to make not only the provisioning but also the runtime analysis more transparent.  The GitDeploy Dashboard provides information about the app and stores the data in a log file for further downstream analysis.  The collective log information from all apps is stored in GitDeploy, after being made anonymous, provided to interested parties via a REST API for further analysis and product improvements.

> GitDeploy works with Heroku, Microsoft Azure, Amazon Web Services, Cloud Foundry, Flynn, Docker, and other leading cloud platforms.

Might be misleading, GitDeploy uses Flynn as the underlying PaaS, but we could aim to support more PaaS software. What you probably meant is, that Apps that run on GitDeploy are automatically cloud-ready and run on each of the above services.

**Proposal**
Our three core principles are:

1. Gitdeploy provides a hassle free way to test and run cloud applications.
2. Gitdeploy solves complex cloud configuration management on the fly.
3. Gitdeploy manages time bounded *deployment*.

We could also replace number 2 and make it:
"Gitdeploy makes the cloud accessible for developers."


## How it Works
**Step 1 - Create a badge for your Git Repository**
![Add GitDeploy to a Git Repository](http://i.imgur.com/fuVaSP6.png)
*Previous title: Step 1 - Add GitDeploy to a Git Repository*

**Step 2 - Copy the Markdown Code**
![Step 2 - Copy the markdown code](http://i.imgur.com/lDjM4yI.png)

**Step 3 - Add the Badge to your README.md**
![Step 3 - Add the badge to your README.md](http://i.imgur.com/RuLVGCJ.png)

Step 4 - Create Configuration
![Step 4 - Create Configuration](http://i.imgur.com/SK9Tdwn.png)

Step 5 - Press the green "GitDeploy" Button
![Step 5 - Create Configuration](http://i.imgur.com/ng7oPBm.png)

**Step 6 - Wait for GitDeploy to Install your App in the Cloud**
![Step 6 - Wait for GitDeploy to Install your App in the Cloud](http://i.imgur.com/3pyAITy.png)
<insert jpg>
*Previous title: Step 6 - Define the GitDeploy Runtime Parameters*

*Step 7 - The GitDeploy Dashboard opens automatically*
![Step 7 - The GitDeploy Dashboard opens automatically](http://i.imgur.com/72mXpEY.png)
*Previous title: Step 7 - Open the GitDeploy Dashboard*

Final Step - Your App is now live!
![Final Step - Your App is now live!](http://i.imgur.com/NuGRaSB.png)

## Open Source
Gitdeploy is an Open Source software product [available on GitHub](https://github.com/ory-am/gitdeploy). The software is free and does not involve any proprietary software. GitDeploy uses Flynn, an Open Source Micro PAAS, to set up the runtime environment. The Gitdeploy time bounded cloud environment uses Docker, an Open Source Linux container technology, as part of the solution. GitDeploy provisions to AWS as the main cloud platform.

## About
GitDeploy was started by [Aeneas Rekkas](https://aeneas.io), a computer science student and founder of Ory, a software company based in Munich, Germany [www.ory.am](https://www.ory.am). He is the lead developer in the [www.serlo.org](https://www.serlo.org) digital learning platform.
