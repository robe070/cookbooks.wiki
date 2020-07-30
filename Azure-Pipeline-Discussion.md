# Introduction
This section covers the discussion on the design and implementation around the Azure Pipelines. There can be two possible Pipelines.
1. Azure Scalable Custom Image
The idea is to have simple pipelines that build the images, performs testing on the image (creating a VM and firing scripts, using templates for full integration tests) and outputs the image URLs artefacts.
Target Repository: 
https://github.com/robe070/cookbooks/tree/feature/azure-images

2. Azure Scalable Marketplace Image
The idea is to test the deployed images to the Azure Marketplace in the preview mode. This Pipeline should run the tests on the template using the ARM template test toolkit.

**Reference**:
https://github.com/robe070/cookbooks/issues/19

**Target Repository:** 
https://github.com/robe070/azure-quickstart-templates

## Azure Scalable Custom Image
The role of pipelines is to build and test all six images with a provision to run the Pipeline for selected images manually. 

1. Variables:
The use of Azure Pipeline variables to control the Pipeline.

2. Agents:
Use of Azure Windows Agents to run the build tasks

3. Tests:
Preferred to use the Pester Powershell Module to run the Tests or use of Common Powershell script that executes all the tests as a separate task.
Specify version for the Pester PS Module.
    * Paster
Introduce PasterTest.ps1 consists of the tests for each PS Test Script and generates NUnit.xml which is used by the Pipeline.
 `>PasterTest.ps1 -output outputresults.xml`
    * Common PS Test Script
All Tests script that executes all the tests.

    **Note**: Azure Pipelines Graphical UI is dependent on Test Frameworks.

4. End of the Pipeline:
Run the build, tests, templates tests and generate the image URLs as Artefacts.

### Design Considerations for the Azure Pipeline
1. Ability to create and use the new Resource Group for the images run using Azure Pipeline.
Suggestion: We can create a new Resource Group based on the version variable that gets incremented on each build.
2. Each Image creation and testing is a separate job run by a different Agent to fasten the deployment.
3. Continue on Error strategy to publish the six artefacts
4. Customize running selective images.
5. Manual Run of Pipeline is the way to go.

## Azure Scalable Marketplace Image
This separate Azure Pipeline to verify the Azure QuickStart Template Repository which validates the templates.

Repository:
[https://github.com/robe070/azure-quickstart-templates](https://github.com/robe070/azure-quickstart-templates)

Trigger on Submit the PR
1. ARM Template Test Toolkit pipeline is running
2. Provide recommendations

`[+] adminUsername Should Not Be A Literal (24 ms)`
`[+] apiVersions Should Be Recent (18 ms)`
`[+] artifacts parameter (16 ms)`
`[+] DeploymentTemplate Schema Is Correct (17 ms)`
`[+] IDs Should Be Derived From ResourceIDs (15 ms)`
`[-] Location Should Not Be Hardcoded (41 ms)`
     `azuredeploy.json must use the location parameter, not resourceGroup().location (except when used as a default value in the main template)`

Refer [https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/test-toolkit](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/test-toolkit)

# Cost for Microsoft Hosted Agents
The prices increase 40$ for Microsoft and 15$ for each self-hosted agents.

![Microsoft Hosted Agents Pricing](https://i.imgur.com/qqkznVO.png)

**Reference:**
https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/

# Future Prospect
1. Preview and Release Automated using the Pipelines
