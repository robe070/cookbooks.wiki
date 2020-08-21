Discuss with Varun

### Image Pipeline
1. The Image pipeline is always manually run. There are no automated triggers. 
2. The pipeline is generally run off the `debug/paas` branch, to produce a new set of images. Whilst developing enhancements to the pipeline, the feature branch may be used as it has been - `feature/azure-images`.
2. When images are handed over to the Architect for submission to Azure Marketplace merge `debug/paas` branch to `patch/paas`. (If a feature branch was used to build the images, first merge the feature branch to `debug/paas`)
3. When going live with the images merge `patch/paas` to `support/scalable` branch.

### Template Pipeline
1. The Template pipeline is automatically run on a pull request or push to the `feature/azure-images` branch. 
2. When template is handed over to the Architect for submission to Azure Marketplace merge `debug/paas` branch to `patch/paas`. (If a feature branch was used to build the images, first merge the feature branch to `debug/paas`)
3. When going live with the template merge `patch/paas` to `support/scalable` branch.