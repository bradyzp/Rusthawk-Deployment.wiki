Welcome to the Rusthawk-Deployment wiki!


Plan:
>Author a deployment configuration using DSC to automate as much as possible of the process of configuring all of the machines required for a basic domain setup with general services to include a file server.
>Basing some of this off of the MSFT xSafeHarbor code example - utilizing some lessons learned for how to automatically provision and configure VM's using DSC.


How it Works:
>Configuration script will be initiated from the Hyper-V Host (Longterm goal: allow execution from an Administration Workstation, possibly target multiple Hyper-V hosts for distributed deployment)
>DSC xHyper-V module includes resources to provision VHDs, copy files to the VHDs from the Hyper-V Host, create VM Switches, and create the VM's. This module is used exclusively to provision the actual Virtual Machines into which DSC configuration will be injected.
>>Initial DSC configurations will be injected upon VM creation utilizing the xVHDFile DSC Configuration block - .mof files can be staged in Windows/System32/Configuration/Pending.mof to execute on next run of the LCM.
>>Virtual Machines will also be injected with startup/LCM Configuration scripts that will execute based on configurations in the unattend.xml file (also injected into the system drive).

>At this point we are basically good - however we also want to configure a DSC Pull server so that any further/changed configurations can be automatically pulled by the nodes.

