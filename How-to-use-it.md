## User guide

This project is developed on Windows 10 (64bits) 

Note : _I'm using the `git bash` in order to execute bash scripts on Windows_

### Step 1

Clone 🐑 the [Salesforce-Profiles-Deployment](https://github.com/benahm/Salesforce-Profiles-Deployment) github repository

### Step 2

Open the project in Visual Studio Code 💻

### Step 3

Update the `config/config.properties` file section `## TO UPDATE ##`
* `API_VERSION` : Salesfore API version that you want to use to deploy the profiles
* `SOURCE_ORG `: Source org alias 
* `TARGET_ORG `: Target org alias

Update the `profiles.list` file add the list of profiles 🎭 you want to deploy

### Step 4

In Visual Studio Code 💻 Hit `CTRL + SHIFT + B` on your keyboard ⌨️

You should have a list of tasks
* `1-profiles:list:metadatatypes` : list all the metadatas related to profiles from Source & Target org
* `2-profiles:generate:retrieve:packagexml` : 
* `3-profiles:retrieve:package` :
* `4-profiles:generate:deploypackage` :
* `5-profiles:clean` :
* `6-profiles:deploy` :







