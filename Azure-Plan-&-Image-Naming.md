The Image Name is restricted to 15 characters - its a limitation of Windows computer names. It also needs to be different from the previously published image hence the "-1" on the end. So I've shortened the Plan to allow for extensions like w191909-14-2-10 for the image name.

Windows Version | LANSA Version | Offer | Plan (aka SKU) | Image Name
-- | -- | -- | -- | --
Windows Server 2019 Datacenter | V14 SP2 | lansa-scalable-license | w19d-14-2 | w19d-14-2-1
Windows Server 2016 Datacenter | V14 SP2 | lansa-scalable-license | w16d-14-2 | w16d-14-2-1
Windows Server 2012 R2 Datacenter | V14 SP2 | lansa-scalable-license | lansa-scalable-license-14-2 | w12r2d-14-2-11
Windows Server 2019 Datacenter | V15 GA | lansa-scalable-license | w19d-15-0 | w19d-15-0-1
Windows Server 2016 Datacenter | V15 GA | lansa-scalable-license | w16d-15-0 | w16d-15-0-1
Windows Server 2012 R2 Datacenter | V15 GA | lansa-scalable-license | w12r2d-15-0 | w12r2d-15-0-1

When the image is published to production, the version numbers must be incremented in the [LANSA Images Cookbooks pipeline](https://dev.azure.com/VisualLansa/Lansa%20Azure%20Scalable%20License%20Images/_apps/hub/ms.vss-ciworkflow.build-ci-hub?_a=edit-build-definition&id=7&view=Tab_Variables), ready for the next build

