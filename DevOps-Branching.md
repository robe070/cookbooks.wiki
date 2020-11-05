## Azure

### AWS & Azure Image Pipelines
Repo: robe070/cookbooks

Yes, two pipelines are run off the same repo. The two pipelines share a lot of code so its important to test both pipelines when changes intended for one are committed.
1. The Image CI is automatically run on a pull request to the `debug/paas` branch. 
2. The Image Build pipeline is generally run off the `debug/paas` branch, to produce a new set of images. Whilst developing enhancements to the pipeline, the feature branch may be used as it has been - `feature/azure-images`.
2. When images are handed over to the Architect for submission to Azure Marketplace, merge `debug/paas` branch to `patch/paas`. (If a feature branch was used to build the images, first merge the feature branch to `debug/paas`)
3. When going live with the images, merge `patch/paas` to `support/scalable` branch.
4. **_Either_** tag support/scalable with AMP SKU ID (Plan)/Version of latest image build. Right now that is `w19d-15-0-1`, **_and/or_** tag support/scalable with [a reference to the AWS MP image version] of latest image build.

### Azure Template Pipeline
Repo: lansa/azure-quickstart-templates
1. The Template pipeline is automatically run on a pull request or push to the `support/scalable` branch. 
2. When submitting, Solution Template package to AMP ensure that merge `feature/*` is merged  to `support/scalable` branch.
3. When going live, tag support/scalable with AMP SKU ID(Plan)/Version. Right now that is `custom-0-0-2`

### AWS Template Pipeline
Repo: lansa/aws-templates
1. The Template pipeline is automatically run on a pull request or push to the `support/scalable` branch. 
2. When submitting, Solution Template package to AMP ensure that merge `feature/*` is merged  to `support/scalable` branch.
3. When going live, tag support/scalable branch with [a reference to the AWS MP template version]