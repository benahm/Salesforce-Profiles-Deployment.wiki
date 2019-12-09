## User guide

This project is developed & tested on `Windows 10` (64bits) (but it should work just fine on `Linux` & `OSX`) 

Note : _I'm using the `git bash` in order to execute bash scripts on Windows_

### Step 1️⃣

Clone 🐑 the [Salesforce-Profiles-Deployment](https://github.com/benahm/Salesforce-Profiles-Deployment) github repository

### Step 2️⃣

Open the project in Visual Studio Code 💻

### Step 3️⃣

Update the `config/config.properties` file section `## TO UPDATE ##`
* `API_VERSION` : Salesfore API version that you want to use to deploy the profiles
* `SOURCE_ORG `: Source org alias 
* `TARGET_ORG `: Target org alias

Update the `profiles.list` file add the list of profiles 🎭 you want to deploy

### Step 4️⃣

In Visual Studio Code 💻 Hit `CTRL + SHIFT + B` on your keyboard ⌨️

You should have a list of tasks
1. `profiles:list:metadatatypes` : list all the metadatas related to profiles from the Source & Target org
2. `profiles:generate:package` : generate the profiles package
3. `profiles:deploy:package` : deploy the profiles package

Execute all these scripts with the given order if the profiles package is deployed successfully ✅ then no need the check the step 5

### Step 5️⃣

Additional cleaning 🧹 maybe required like

* Standard fields

The scripts don't clean standard fields (_cause it's more complex to list compared to custom fields_)    

If you get a deployment error like : 

`In field: field - no CustomField named Campaign.CampaignImageId found`

You should update the `config/additionalClean.list`

Add the field with the prefix CustomField : `CustomField:Campaign.CampaignImageId`

Run the `profiles:clean:package` and then rerun the `profiles:deploy:package` to redeploy



