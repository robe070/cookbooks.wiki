# AWS Image CD Pipeline 
1. Takes the master template in the `support/scalable` branch and updates the `ap-southeast-2`  entries in the 2 mapping tables with the AMI ids from the Image CI artifacts. New task `Update AMI Mapping` task added to `S3 template upload` job.
2. Uploads all the templates to the isolated S3 folder. `S3 Upload: Lansa` task in `S3 template upload` job (already done)
3. Test all the images. `IMG Test*` jobs (already done)
4. Commits the master template changes to the `aws-templates` git repo in `support/scalable` branch and pushes changes to GitHub. New job `Commit AMI Changes`
5. 