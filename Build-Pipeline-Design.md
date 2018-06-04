# Build Pipeline Design

There are two build pipelines defined:

## 1. Create a DevTest Lab with cost control policies and golden image

1. Create an Azure resource group for subsequent steps

    1. Naming pattern: `<Prefix>-<Lab Name>-<Environment>-<Suffix>`
        - Default prefix: `Alithya-DevTestLabs`
        - Default lab name: `DB-Dev-Course`
        - Environments: `dev`, `test`, `stag`, or `prod`
        - Default suffix: `rg`

    2. Default location: `Canada Central`

    3. The resource group should be used exclusively for the DevTest Lab and related resources deployed in next step

2. Deploy a DevTest Lab inside the resource group, along with pre-defined cost control policies

    1. Auto-shutdown for lab VMs: 5:00 PM every day, notification disabled
        > Email notification of auto-shutdown will be enabled when deploying lab VM for a specific user

    2. Auto-start for lab VMs: 8:45 AM every weekday
        > Auto-start schedule is a global policy per lab, and can't be customized at VM level. It usually takes about 10 to 15 minutes for a lab VM to fully boot up, and becomes usable around 9:00 AM

    3. Cost threshold: $100 CAD per month
        - Alert notifications: 75%, 100%

    4. Maximum number of VMs per user: 1

    5. Maximum number of VMs per lab: 999

    6. Allowed lab VM sizes: `Standard_B2s`, `Standard_B2ms`

3. Copy a VHD file from pre-defined location to the lab

    > The VHD file is exported from a customized VM tailored for the lab

    1. Source VHD file:
        - Azure resource group: `Alithya-DevTestLabs-Src-rg`
        - Azure Storage account: `alithyadevtestlabs`
        - Blob container: `vhd-file`
        - Filename: `DB-Dev-Course-Model1.vhd`

    2. Destination VHD file:
        - Azure resource group: the resource group of the lab
        - Azure Storage account: the only one storage account in the resource group
        - Blob container: `vhd-file`
        - Filename: `DB-Dev-Course-Model1.vhd`

4. Create a custom image in the DevTest Lab, from the copied VHD file

    1. Custom image name: `DB-DevCourse-VM-Image-Model1`

    2. Custom image description: details about the operating system, installed software, customized settings, and etc.

## 2. Invite lab user and create lab VM for invited user

1. Invite an external user to Azure AD, by sending an invitation email to him/her.

    >Subsequent steps are executed before user accepts the invitation. So the pipeline is streamlined. There is no need to wait

2. Assign `DevTest Labs User` role to the invited user, with a scope of the lab

3. Create a lab VM for the invited user, along with cost control policies

    1. Auto-start global policy: opted-in

    2. Auto-shutdown policy:
        - Notification: activated
        - Email recipient: the invited user
        > Before 30 minutes of auto-shutdown, the user will receive an email. From there, s/he will be able to postpone the shutdown for one hour, two hours, or completely skip it

    3. Owner: the invited user

    4. Login credential:
        - Username: string before `@` of the email address of the invited user
        - Password: random generated

    5. `userEmailAddress` tag: the email address of the invited user (for future use)

4. Create another local administrator account `LabAdmin` in the lab VM for maintenance

5. Modify time zone setting of the lab VM

6. Send an email to the invited user using SendGrid
    - Attachment: RDP file of the lab VM
    - Email body: login information
