The AWS pipelines are fundamentally different to the Azure pipelines because the AWS publishing process is a single process that includes both the images and the templates. For Azure MP they are published separately. 

The AWS Image and AWS Template CD pipelines are therefore logically one pipeline. The AWS Image CD pipeline is required to modify the template to include the latest AMI Ids. It does this in two steps. Firstly the Image CI artifact AMI Ids are inserted for the region `ap-southeast-2`. This is tested and then committed to the `lansa/aws-templates` git repo `support/scalable` branch. Then the Image CI artifacts are copied to the region required for publishing - `us-east-1`. And these new AMI Ids are inserted in the template for the region `us-east-1`. This is then tested and then committed to the `lansa/aws-templates` git repo `support/scalable` branch. So you can see that the Image CD pipeline is intrinsically linked to the template. Further to that, if only the images are being updated, and there are no changes to the template apart from the mandatory changes made by the Image CD pipeline, a shortened version of the Template CD pipeline may be run. By the end of this pipeline, every AMI Id has been tested not only in and of itself, but that the template is referring to the correct AMI Id for both `ap-southeast-2` and `us-east-1`.

The AWS Template CD pipeline then validates the templates using the AMI Ids inserted into the master template by the AWS Image CD pipeline. Firstly it runs the tests in the region `ap-southeast-2` to ensure the templates pass the tests using the `TemplateUrl` parameter in its algorithmic form, thus validating usage of the templates by developers. Then a single test is run in `us-east-1` to ensure the templates pass the tests using the `TemplateUrl` parameter in its literal form. This literal form is a requirement of the AWS publishing process.

Once the listing has been accepted by AWS Marketplace and its now in preview the focus shifts to validating the changes made to the templates by AWS Marketplace. AWS make 2 changes. The first is to change the AMI Ids in every supported region for every image version we publish. The second is to validate that the TemplateUrl parameter has been changed correctly. Given the algorithmic nature of the changes made by AWS Marketplace for the AMI Ids, it seems reasonable to limit the tests so that each Image version (6 of) is used once in a test, that each shoe size is used just once in a test, and that each of those tests is performed in a different region. Once for Preview and once when Live. Thus there are 12 tests in total. The regions chosen are presumed to be the most important for LANSA customers: 

For Preview: US East (N. Virginia), US West (N. California), US West (Oregon), Asia Pacific (Tokyo), Europe (London) and Europe (Paris). 

For Live: US East (Ohio), Asia Pacific (Sydney), Canada (Central), Europe (Frankfurt), Europe (Ireland) and Europe (Stockholm).

The complete list of regions may be found here under Regional Endpoints: https://docs.aws.amazon.com/general/latest/gr/rande.html and a current region list is also saved here in case the previous link breaks: https://github.com/robe070/cookbooks/issues/118. And the tables can be used to map to the Region Code.

**Note: All tests should be in their own Stage. 1 job per stage creating 1 CF stack and testing it**

**Note: All Preview (Stage 8) and Live (Stage 10) tests must be run in the Alternate AWS account to prove that a customer can access them. The example test in the Template CD pipeline have been changed to use this alternate account. Its named `Alternate AzureDevOps`**

## AWS Image CD Pipeline 
### Inputs
1. Image CI Artifacts
2. `lansa/aws-templates` git repo `support/scalable` branch

### Stages
1. **Update AUS AMIs**: [Issue 119](https://github.com/robe070/cookbooks/issues/119)
Takes the master template in the `support/scalable` branch and updates the `ap-southeast-2`  entries in the 2 mapping tables with the AMI ids from the Image CI artifacts. New task `Update AUS AMI Mapping` task added to `S3 template upload` job.
2. **S3 Upload**:
Uploads all the templates to the isolated S3 folder. `S3 Upload: Lansa` task in `S3 template upload` job (already done)
3. **AUS IMG Tests**: 
Test all the `ap-southeast-2` images. `AUS IMG Test*` jobs (already done)
4. **Copy AMIs to US**: [Issue 121](https://github.com/robe070/cookbooks/issues/121)
Copies the AMIs to `us-east-1` ready for publishing. `Publish *` jobs (already done)
5. **Commit AUS template changes**: [Issue 116](https://github.com/robe070/cookbooks/issues/116), [Issue 120](https://github.com/robe070/cookbooks/issues/120)
Commits the master template changes to the `aws-templates` git repo in `support/scalable` branch and pushes changes to GitHub. New job `Commit AMI Changes` that has all the `Publish *` jobs as prereqs (These changes now become the default images for all template tests in `ap-southeast-2`)
(Note the preview jobs are deleted)
6. **Update US AMIs**: [Issue 121](https://github.com/robe070/cookbooks/issues/121)
Takes the master template in the `support/scalable` branch and updates the `us-east-1`  entries in the 2 mapping tables with the AMI ids from the Image CI artifacts. New task `Update US AMI Mapping` task added to `S3 template upload` job.
7. **S3 Upload**: 
Uploads all the templates to the isolated S3 folder. Copy of `S3 Upload: Lansa` task in `S3 template upload` job. 
8. **US IMG Tests**: [Issue 122](https://github.com/robe070/cookbooks/issues/122)
Test all the `us-east-1` images. `US IMG Test*` jobs (new - just copies of the `ap-southeast-2` tests, using a different region)
9. **Commit US template changes**: [Issue 123](https://github.com/robe070/cookbooks/issues/123)
Commits the master template changes to the `aws-templates` git repo in `support/scalable` branch and pushes changes to GitHub. New job `Commit US AMI Changes` that has all the `US IMG Test*` jobs as prereqs (These changes now become the default images for all template tests in `us-east-1`).
Merge `support/scalable` branch into `support/scalable_marketplace` branch and push to GitHub
10. **Marketplace**: [Issue 124](https://github.com/robe070/cookbooks/issues/124)
Manual step. Submit US AMIs to AWS MP.
Manually update a copy of the Product Load Form (today's date in the name) with the US AMIs.

So at the end of the Image pipeline, the template in `support/scalable` branch with AUS and US AMIs updated and they have been tested, but not what is in `support/scalable_marketplace` which has only been merged, which should only have the `TemplateUrl` differences.

11. **S3 Upload template**: 
This is a step that is not in the Image Release pipeline. This step is to execute part of the Template Release pipeline. If this update to the AWS Marketplace listing is just to update the images, use the Template CD pipeline to upload the template to S3. This is done by setting all steps to manual when releasing. Nothing will automatically deploy. Now go to the `S3 support/scalable` step and deploy that and continue with the remaining steps as normal.

Note there is no Preview step any longer. That step is only in the Template CD pipeline

## AWS Template CD Pipeline
### Inputs
1. `lansa/aws-templates` git repo `support/scalable` branch. Cannot use the Template CI pipeline artifact because of the template changes that are required to be made by the Image CD pipeline. And the Template CI pipeline artifact is, typically, the Pull Request commit BEFORE its merged. It seems better to be using the commit after its merged to `support/scalable`. This branch has the Template URL parameters set to an algorithm that uses the git branch template parameter to locate the nested templates.
2. `lansa/aws-templates` git repo `support/scalable_marketplace` branch. This branch has the Template URL parameters set to the S3 folder url that is used for publication to AWS Marketplace. That is the only difference.

### Stages
1. **Merge patch/paas**: 
Manual step. Merge robe070/cookbooks repo debug/paas to patch/paas
2. **S3 patch/paas**:
Upload the support/scalable branch to S3 patch/paas sub folder. This version of the templates is using the git branch template parameter to locate the nested templates.
3. **Shoe Size & VPC Tests**: [Issue 115](https://github.com/robe070/cookbooks/issues/115) [Issue 129](https://github.com/robe070/cookbooks/issues/129)
Test all the variants of the templates using the templates in S3 patch/paas in region ap-southeast-2.
4. **Merge to Marketplace** [Issue 128](https://github.com/robe070/cookbooks/issues/128)
Merge `support/scalable` into `support/scalable_marketplace`
All shoe size tests and VPC tests are prerequisites.
5. **S3 support/scalable**: [Issue 126](https://github.com/robe070/cookbooks/issues/126)
Use `support/scalable_marketplace` resource to upload this branch's template to S3 support/scalable.  **(Note that the current Template URL for nested templates uses the support/scalable/marketplace folder so that needs to be changed)**
6. **Validate Template URL**: [Issue 130](https://github.com/robe070/cookbooks/issues/130)
Test the Small Size template only using the templates in S3 support/scalable using region us-east-1. This validates that the template URLs are correct for publication.
7. **Submit to AWS & Wait for Preview**: 
Manual Step: Upload Product Load Form to AWS Marketplace. This should have been updated with AMI IDs in the Image CD pipeline. Check that this has occurred. Wait for response from AWS Marketplace. Enter AWS Marketplace URL somewhere (see *Inputting a Template URL* section below)?
8. **Marketplace URL Tests**: [Issue 132](https://github.com/robe070/cookbooks/issues/132)
Use the URL provided by AWS Marketplace to execute template Shoe Size tests in various Regions around the world. This requires data entry on the fly. See *Inputting a Template URL* section below.
9. **Wait for Live**: 
Manual step. Go live with the listing.
Wait for the listing to be live.
10. **Run live tests**: [Issue 133](https://github.com/robe070/cookbooks/issues/133)
Use the URL provided by AWS Marketplace to execute template Shoe Size tests in various Regions around the world. This requires data entry on the fly. See *Inputting a Template URL* section below.


### Inputting a Template URL
1. Outside of pipeline, save the Template Base URL into a file in S3. In a task, read this S3 file. Then use `Write-Host ##vso[task.setvariable variable=TemplateBaseUrl;]testvalue` to change a pipeline variable's value. `TemplateBaseUrl` is a global variable. This is the preferred method.
2. Start a new pipeline and we could update the variable when you queue the release pipeline.

### Committing Template Changes
There is documentation [here](https://docs.microsoft.com/en-us/azure/devops/pipelines/scripts/git-commands?view=azure-devops&tabs=classic).

That documentation describes a Build Option called "Allow scripts to access OAuth token". I could not find it. Maybe its no longer required. Maybe just setting the project repository permissions is sufficient?

And maybe we need to resort to using a PAT: [Pushing to git](https://stackoverflow.com/questions/55762417/how-to-push-build-artifacts-to-git-repository-using-powershell-script-during-azu/55762841#55762841). Must ensure that the PAT is in a secret variable and that its not logged.
