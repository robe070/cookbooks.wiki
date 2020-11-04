One way to test the Azure templates is to create a PR. The problem with this is that it takes a long time. But for trivial changes to the template its all that is required.

When making major changes to the template, it is better to launch the template manually and leave it running so that for 2nd and subsequent occasions the re-deployment is much quicker.

The Powershell script `robe070\cookbooks\scripts\Deploy-AzureResourceGroup.ps1` is used to create the template and to re-deploy it. Running the script a second time will create all resources that have not yet been created. Sometimes this means that a resource needs to be deleted manually, like a VM in a ScaleSet, so that the resource is re-created.

```
cd scripts
.\Deploy-AzureResourceGroup.ps1 'Australia East' 'script' -TemplateParameterFile '.\test.parameters.json'
```

But first you need to create a database to speed up the launch of the template. See [database setup note](https://www.evernote.com/l/AA2yqmzpa_lMe4apelBemQccuTB7lOa8E7o/).

