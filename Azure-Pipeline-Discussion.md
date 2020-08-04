# Introduction
This section covers the discussion on the design and implementation around the Azure Pipelines. There can be two possible Pipelines.
1. Image Pipeline
The idea is to have simple pipelines that build the images, performs testing on the image (creating a VM and firing scripts, using templates for full integration tests) and outputs the image URLs artefacts.
Target Repository: 
https://github.com/robe070/cookbooks/tree/feature/azure-images

2. Template Pipeline
The idea is to test the Template before `publishing` to the Azure Marketplace. This Pipeline should run the tests on the Template using the ARM template test toolkit.

**Reference**:
https://github.com/robe070/cookbooks/issues/19

**Target Repository:** 
https://github.com/robe070/azure-quickstart-templates

## Image Pipeline
The role of this pipeline is to build and test all six images with a provision to run the Pipeline for selected images manually. 
There can be two flows:
1. `Automated Flow with staging points` ~~With Manual Intervention~~ `Is this the main pipeline thats automatically run when an event in the repo occurs like a push or PR?`
   1. Build Custom Image -> Test Custom Image -> Test Custom Image Deployment using Template ~~-> Test Custom Image in regions~~

      `-> Wait for Image to be in Preview`

      -> Manual Preview Deployment -> Test Preview Image Deployment using `Production` Template `in regions`

      `-> Wait for Image to be in Production`

      -> Manual Production Deployment -> Test Production Image Deployment using `Production` Template `in one USA Region`

2. `Separate Pipelines to be individually run on an ad hoc basis`

   1. Build Custom Image -> Test Custom Image -> Test Custom Image Deployment using Git Repo Template ~~ -> Test Custom Image in regions~~

   2. Manual Preview Deployment -> Test Preview Image Deployment using `Published` Template `in regions`

   3. Manual Production Deployment -> Test Production Image Deployment using `Published` Template `in one USA Region`

Please find below modules used in the Azure Pipelines
1. Variables:
The use of Azure Pipeline variables to control the Pipeline.

2. Agents:
Use of Azure Windows Agents to run the build tasks

3. Tests:
Preferred to use the Pester Powershell Module to run the Tests or use of Common Powershell script that executes all the tests as a separate task.
Specify version for the Pester PS Module.
    * Pester
Introduce PesterTest.ps1 consists of the tests for each PS Test Script and generates NUnit.xml which is used by the Pipeline.
 `>PesterTest.ps1 -output outputresults.xml`
    * Common PS Test Script
All Tests script that executes all the tests.

    **Note**: Azure Pipelines Graphical UI is dependent on Test Frameworks.

The tests consist of testing each image with the below options
* Test Image (which verifies each image by deploying in the VM)
* Test Deployment (which run Tests against each image post-deployment with proper stack using Templates - with an option to check for multiple regions)

4. End of the Pipeline:
Run the build, tests, templates tests and generate the image URLs as Artefacts.

### Design Considerations for the Azure Pipeline
1. Ability to create and use the new Resource Group for the images run using Azure Pipeline.
Suggestion: We can create a new Resource Group based on the `VersionText specified to build the image`.
2. Each Image creation and testing is a separate job run by a different Agent to quicken the deployment.
3. Continue on Error strategy to publish the six artefacts
4. Customize running selective images.
5. Manual Run of Pipeline is the way to go.
6. Handling of multiple regions using deployment stack options for any particular Image.


## Template Pipeline
This separate Azure Pipeline to verify the Azure QuickStart Template Repository which validates the templates.

Repository:
[https://github.com/robe070/azure-quickstart-templates](https://github.com/robe070/azure-quickstart-templates)

Trigger on Submit the PR `Is this really the trigger? From which repo to which repo?`
1. ARM Template Test Toolkit pipeline is running

   It provides the below recommendations (Sample Output):
```
[+] adminUsername Should Not Be A Literal (24 ms)
[+] apiVersions Should Be Recent (18 ms)
[+] artifacts parameter (16 ms)
[+] DeploymentTemplate Schema Is Correct (17 ms)
[+] IDs Should Be Derived From ResourceIDs (15 ms)
[-] Location Should Not Be Hardcoded (41 ms)
     azuredeploy.json must use the location parameter, not resourceGroup().location (except when used as a default value in the main Template)
```

   Refer https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/test-toolkit

2. `Manual Pre-handover Task -> Test Git Repo Template Deployment using Template for all existing images, and using a mixed set of database options. That is, make sure the major options available in the template are tested`
3. Manual Preview Task -> Test Preview `Template` Deployment using Template `in one USA region`
4. Manual Production Task -> Test Published `Template` Deployment using Template `in one USA region`

~~**Note:** #3 and #4 are a copy of the tests used in the Image Pipeline~~ `They are similar, but not exactly the same`

`**Note:** Once the Solution Template has been published`

# Cost for Microsoft Hosted Agents
The prices increase 40$ for Microsoft and 15$ for each self-hosted agents.

![Microsoft Hosted Agents Pricing](https://i.imgur.com/qqkznVO.png)

**Reference:**
https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/

# Future Prospect
1. `Submitting image & template to Azure Marketplace programmatically, using the Pipelines, for both Preview and Publish steps.`