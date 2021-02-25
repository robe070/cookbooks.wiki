The AWS pipelines are fundamentally different to the Azure pipelines because the AWS publishing process is a single process that includes both the images and the templates. For Azure MP they are separate.

## AWS Image CD Pipeline 
### Inputs
1. Image CI Artifacts
2. `lansa/aws-templates` git repo `support/scalable` branch

### Stages
1. **Update AUS AMIs**: 
Takes the master template in the `support/scalable` branch and updates the `ap-southeast-2`  entries in the 2 mapping tables with the AMI ids from the Image CI artifacts. New task `Update AUS AMI Mapping` task added to `S3 template upload` job.
2. **S3 Upload**:
Uploads all the templates to the isolated S3 folder. `S3 Upload: Lansa` task in `S3 template upload` job (already done)
3. **AUS IMG Tests**: 
Test all the `ap-southeast-2` images. `AUS IMG Test*` jobs (already done) (Note name change to be done)
4. **Copy AMIs to US**: 
Copies the AMIs to `us-east-1` ready for publishing. `Publish *` jobs (already done)
5. **Commit AUS template changes**: 
Commits the master template changes to the `aws-templates` git repo in `support/scalable` branch and pushes changes to GitHub. New job `Commit AMI Changes` that has all the `Publish *` jobs as prereqs (These changes now become the default images for all template tests in `ap-southeast-2`)
(Note the preview jobs are deleted)
6. **Update US AMIs**: 
Takes the master template in the `support/scalable` branch and updates the `us-east-1`  entries in the 2 mapping tables with the AMI ids from the Image CI artifacts. New task `Update US AMI Mapping` task added to `S3 template upload` job.
7. **S3 Upload**: 
Uploads all the templates to the isolated S3 folder. Copy of `S3 Upload: Lansa` task in `S3 template upload` job. 
8. **US IMG Tests**: 
Test all the `us-east-1` images. `US IMG Test*` jobs (new - just copies of the `ap-southeast-2` tests, using a different region)
9. **Commit US template changes**: 
Commits the master template changes to the `aws-templates` git repo in `support/scalable` branch and pushes changes to GitHub. New job `Commit US AMI Changes` that has all the `US IMG Test*` jobs as prereqs (These changes now become the default images for all template tests in `us-east-1`)
10. **Merge changes into Marketplace branch**: 
Merge `support/scalable` branch into `support/scalable_marketplace` branch and push to GitHub
11. **Marketplace**: 
Either manually or programatically submit US AMIs to AWS MP.
Manually update a copy of the Product Load Form (today's date in the name) with the US AMIs.
12. **S3 Upload template**: 
Manual step - If this update to the AWS Marketplace listing is just to update the images, use the Template CD pipeline to upload the template to S3. This is done by setting all steps to manual when releasing. Nothing will automatically deploy. Now go to the `S3 support/scalable` step and deploy that and continue with the remaining steps as normal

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

* Manual step to merge `support/scalable` into `support/scalable_marketplace`
* Next step must first pull that artifact to update the Agent with the merged commits.
* Then the templates are uploaded to S3 support/scalable, and template tests are run on that.