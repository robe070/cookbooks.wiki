One way to test the Azure templates is to create a PR. The problem with this is that it takes a long time. But for trivial changes to the template its all that is required.

When making major changes to the template, it is better to launch the template manually and leave it running so that for 2nd and subsequent occasions the re-deployment is much quicker.

The Powershell script `robe070\cookbooks\scripts\Deploy-AzureResourceGroup.ps1` is used to create the template and to re-deploy it. Running the script a second time will create all resources that have not yet been created. Sometimes this means that a resource needs to be deleted manually, like a VM in a ScaleSet, so that the resource is re-created.

There are 3 steps:
1. Create a database for yourself in the **existing** database server `testsrv-dp`. Instructions are here: [database setup note](https://www.evernote.com/l/AA2yqmzpa_lMe4apelBemQccuTB7lOa8E7o/).
2. Edit the test.parameters.json file and modify these parameters:
   1. `stackName` to be the name of the resource group you are going to deploy to - a new one just for this deployment. Do not use an existing resource group. Then its easy to remove the entire stack and only the stack by just deleting the resource group.
   2. `databaseName` to be the name of the database you created in step (1).
   3. `databaseLogin` from step (1).
   4. `databaseLoginPassword` from step (1)
3. Run this script, it will create the resource group for you, if its new.
```
cd scripts
.\Deploy-AzureResourceGroup.ps1 'Australia East' '[your new resource group name]' -TemplateParameterFile '.\test.parameters.json'
```

The template will take about 40 minutes to deploy the first time.

When the deployment is complete it will display a list of outputs like this:
```
OutputsString           :
                          Name             Type                       Value
                          ===============  =========================  ==========
                          dbServerName     String                     testsrv-dp.database.windows.net
                          dbName           String                     test-rg
                          lbFqdn           String                     https://agscript.australiaeast.cloudapp.azure.com
                          dbrdpAddress     String                     dbscript.australiaeast.cloudapp.azure.com:50000
                          rdpAddress       String                     script.australiaeast.cloudapp.azure.com:50000
                          offerId          String                     lansa-scalable-license
                          scalesetName     String                     dbscriptm
                          skuId            String                     w19d-15-0
```

use the lbFqdn output as the base url instead of localhost for the following tests:
1. http://localhost/80/cgi-bin/probe returns 200 - SYSTEM READY
2. http://localhost/cgi-bin/lansaweb?about returns 200
3. http://localhost/cgi-bin/lansaweb?wam=DEPTABWA&webrtn=BuildFirst&ml=LANSA:XHTML&part=DEX&lang=ENG returns 200
4. http://localhost/cgi-bin/lansaweb?wam=JSMLICE&webrtn=weblic&ml=LANSA:XHTML&part=DEX&lang=ENG returns 200. (500 indicates an Integrator license error)

To re-deploy the template just run the script again.

ps Do not check your change in for test.parameters.json. If your task requires a parameter file to be checked in, create a new one appropriately named.