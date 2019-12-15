## Overview 

<p align="center"><img src ="https://github.com/benahm/Salesforce-Profiles-Deployment/blob/master/assets/Profiles-Deployment-Overview.PNG?raw=true" alt="logo" width="600"/></p>

This Profiles deployment tool ⚙️ uses the [Metadata API](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_intro.htm) to list the metadatas from the source & target org and build 🏗️ the right [package.xml](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/manifest_samples.htm) file 📝 to extract the profiles from the source and deploy them to the target 

Here is the main scripts & functions 🧰


### listMetadataTypes 📜

This scripts executes multiple actions 

Uses the Salesforce CLI to list the metadata types that the profiles depends on, from the Source & Target org
* CustomApplication
* DataCategoryGroup
* ApexClass
* ApexPage
* CustomObject
* CustomField
* RecordType
* CustomTab
* Layout
* ExternalDataSource
* UserPermission

Then uses some gradle tasks to intersect ✂️ & subtract ➖ the metadata types listed

The following metadata types are intersected

* CustomApplication
* DataCategoryGroup
* ApexClass
* ApexPage
* CustomObject
* CustomTab
* Layout
* ExternalDataSource

The following metadata types are subtracted

* CustomField
* RecordType
* UserPermission

### generatePackage 📦

##### generateRetrievePackageXML 📝

Generate a package xml to retrieve profiles from the source org, using the intersects of the metadata types listed in the first step

##### retrievePackage 🧲

Retrieve the profiles package from the source org, using the Salesforce CLI

##### generateDeployPackage 🏗️

Generate the profiles deploy package from the package retrieved in the step above

##### cleanProfiles ✨

Clean the profiles package generated in the step above

### deployPackage 🚀

Deploy the profiles package to the target org, using the Salesforce CLI

### cleanPackage 🧹

Apply additional cleaning to the package

