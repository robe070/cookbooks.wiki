The AWS pipelines are fundamentally different to the Azure pipelines because the AWS publishing process is a single process that includes both the images and the templates. For Azure MP they are separate.

## AWS Image CD Pipeline 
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

Note there is no Preview step any longer. That step is only in the Template CD pipeline

## AWS Template CD Pipeline
1. 