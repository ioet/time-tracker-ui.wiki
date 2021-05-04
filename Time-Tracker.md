## Road Map
The time tracker is now successfully replacing TSheets and is working for basic registration of time worked on a project by employee and the technologies used. Before getting started with Time Tracker, check this link first [Road Map](https://github.com/ioet/time-tracker-ui/wiki/Time-Tracker-Road-Map)

## Time tracker architecture
* [Context Diagram](https://lucid.app/lucidchart/8d5072d2-66ce-444e-8d80-e333342159f3/edit?referringApp=slack&shared=true&page=0_0#)
* [Containers Diagram](https://lucid.app/lucidchart/8d5072d2-66ce-444e-8d80-e333342159f3/edit?referringApp=slack&shared=true&page=q9gMrgQA3RfD#).

* [API Gateway Components diagram - proposal](https://lucid.app/lucidchart/8d5072d2-66ce-444e-8d80-e333342159f3/edit?referringApp=slack&shared=true&page=M9gMpZn~4KQz#).

* [Deployment - In progress](https://lucid.app/lucidchart/8d5072d2-66ce-444e-8d80-e333342159f3/edit?referringApp=slack&shared=true&page=G6dSba58Fv5t#).
* [Backend Time tracker]()

## Feature Toggles
In the project we are using `Feature Toggles` to implement new features, we can test this `Feature Toggles` with specific users.
To have a record of "Feature toggles", we have a dictionary in order to record new "Feature toggles" created.
* [Adding support for Feature Toggles](https://github.com/ioet/time-tracker-ui/wiki/Adding-support-for-Feature-Toggles)
* [Feature Toggles dictionary](https://github.com/ioet/time-tracker-ui/wiki/Feature-Toggles-dictionary)

How implement a feature toggle.
* [Video: using Feature toggles in the Time tracker](https://drive.google.com/file/d/14RENdopVrfOeBS5ptdo-yrRkgJbc-gJ1/view)
* [Feature toggle unsubscribe](https://github.com/ioet/time-tracker-ui/wiki/Use-of-Feature-Toggles)

## Authentication and Authorization Setup.
* [Authentication and Authorization Setup](https://github.com/ioet/time-tracker-ui/wiki/Authentication-and-authorization-setup)
* [Authentication Authorization plan for time tracker project](https://github.com/ioet/time-tracker-ui/wiki/Authentication-Authorization-plan-for-time-tracker-project)
* [Sign up Validation with Azure Function](https://github.com/ioet/time-tracker-ui/wiki/Sign-up-Validation-with-Azure-Function)




## Repositories
This project have the next repositories:

Time Tracker UI [link to repository](https://github.com/ioet/time-tracker-ui)
```
   - Angular.js v10
   - code-dev
   - Karma-jasmine
   - CI/CD with github Actions
   - semantic-release
```

Time Tracker backend [link to repository](https://github.com/ioet/time-tracker-backend)
```
   - Python v3
   - Pytest
   - flask
   - CI/CD with Azure CLI
   - semantic-release
```


Time Tracker azure-functions [link to repository](https://github.com/ioet/time-tracker-azure-functions) 
```
   NodeJS 10
   Serverless
   Azure CLI.
```

***Note:*** The configuration and the versions used are in the REAME.md of each repository. 

## Tracking of tasks 
We are using Jira software, with week-long sprints [link to Jira](https://ioetec.atlassian.net/secure/RapidBoard.jspa?projectKey=TT&rapidView=31)


