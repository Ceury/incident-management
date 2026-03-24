# Getting Started

Welcome to your new project.

It contains these folders and files, following our recommended project layout:

File or Folder | Purpose
---------|----------
`app/` | content for UI frontends goes here
`db/` | your domain models and data go here
`srv/` | your service models and code go here
`package.json` | project metadata and configuration
`readme.md` | this getting started guide


## Next Steps

- Open a new terminal and run `cds watch`
- (in VS Code simply choose _**Terminal** > Run Task > cds watch_)
- Start adding content, for example, a [db/schema.cds](db/schema.cds).


## Learn More

Learn more at https://cap.cloud.sap/docs/get-started/.



# CAP Application
## Create a project
cds init --add nodejs incident-management
## Install Dependencies
npm install
## Start CAP server
cds watch
## Add schema
../db/schema.cds
## Add service
../srv/services.cds
## Generate CSV values templates
cds add data


# Fiori elements
Ctrl + Shift + P > 
Fiori: Open Application Generator

Ctrl + Shift + P >
Fiori: Open Application Info

Preview application
"watch-incidents": "cds watch --open ns.incidents/index.html?sap-ui-xx-viewCache=false --livereload false"

## Add filters fields

## Configure tables

## Add Custom logic
add ../srv/service.js

## Add Authorization
add package.json => [development]/auth/users

## Add test cases
npm add -D @cap-js/cds-test
add test/test.js
add package.json => scripts/test
npm run test

# Prepare for production

## Add hana cloud
cds add hana --for production
add package.json => [production]/db/hana

Check production environment configuration
cds env 

## Configure SAP Authorization and Trust Manage service
cds add xsuaa --for production

add package [production]/auth/xsuaa
add ../xs-security.json

## Add configuration for SAP Build Work Zone, Standard Edition
cds add workzone-standard
add package.json => destination, html5-repo, workzone-standard

verify pacakage.json, manifest.json, ui5-deploy.yaml and xs-app.json
../app/incidents npm install

## run a test build
cds build --production


## Deploy to Cloud Foundry

cf api https://api.cf.us10-001.hana.ondemand.com
cf login
cf target -o d74c556atrial -s dev
cds up
npm install
cds up

cds up => cds add mta, mbt build, cf deploy

    Check if all serices have been created
cf services

    Check if the apps are running
cf apps

    Deploy your application in SAP BTP Cloud Foundry
mbt build
cf deploy mta_archives/incident-management_1.0.0.mtar 
