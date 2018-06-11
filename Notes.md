# Notes for quick search <!-- omit in toc -->

TOC

- [Generate random suffix for VM name](#generate-random-suffix-for-vm-name)
- [Get the progress of VHD file copying](#get-the-progress-of-vhd-file-copying)
- [Silent install SSDT](#silent-install-ssdt)
- [Scripts](#scripts)
- [Useful references](#useful-references)
- [Some toughts](#some-toughts)
- [Auto-start of lab VM](#auto-start-of-lab-vm)
- [Auto-shutdown of lab VM](#auto-shutdown-of-lab-vm)
- [Auto-shutdown of Lab](#auto-shutdown-of-lab)
- [Auto-start policy of lab](#auto-start-policy-of-lab)
- [Import AzureAD module to Hosted 2017 agent](#import-azuread-module-to-hosted-2017-agent)
- [Assign VM to certain user while creating it](#assign-vm-to-certain-user-while-creating-it)
- [Fetch VHD file into Azure Blob storage container from certain URL](#fetch-vhd-file-into-azure-blob-storage-container-from-certain-url)
- [Output build variables from PowerShell script and use it](#output-build-variables-from-powershell-script-and-use-it)
- [Ensuring user is logged in with an Azure AD global admin](#ensuring-user-is-logged-in-with-an-azure-ad-global-admin)
- [Get the RequiredResourceAccess from an Azure AD ServicePrincipal](#get-the-requiredresourceaccess-from-an-azure-ad-serviceprincipal)
- [Set the RequiredResourceAccess for an Azure AD ServicePrincipal](#set-the-requiredresourceaccess-for-an-azure-ad-serviceprincipal)
- [Output of ARM template deployment](#output-of-arm-template-deployment)

## Generate random suffix for VM name

1. Output `$invitedUserId` in PowerShell script `Register-LabUser.ps1`.

2. Use `$invitedUserId` or `targetEmailAddress` in VM ARM template

   ```JSON
    "variables": {
        "vmNameSuffix": "[substring(uniquestring(parameters('invitedUserId')), 0, 9)]",
        "vmName": "[concat(parameters('vmPreFix'), variables('vmNameSuffix'))]"
    },
   ```

## Get the progress of VHD file copying

The status of blob copy can be retrieved by `Get-AzureStorageBlobCopyState` cmdlet:

```PowerShell
$srcStorageAccount = Get-AzureRmStorageAccount -ResourceGroupName "srcRg" -Name "srcAcct"
$destStorageAccount = Get-AzureRmStorageAccount -ResourceGroupName "destRg" -Name "destAcct"

Start-AzureStorageBlobCopy -SrcBlob "golden-image.vhd" -SrcContainer "vhd-image" -Context $srcStorageAccount.Context -DestBlob "golden-image.vhd" -DestContainer "vhd-image" -DestContext $destStorageAccount.Context

do {
    $status = Get-AzureStorageBlobCopyState -Blob "golden-image.vhd" -Container "vhd-image" -Context $destStorageAccount.Context
    Write-Host "The status of VHD file copying is: " + $status.Status + " (" + [int32](($status.BytesCopied / $status.TotalBytes)*100) + "%)"
    Start-Sleep -Seconds 3
} while ($status.Status -eq "Pending")
```

## Silent install SSDT

```dosbatch
SSDT-Setup-ENU.exe /layout c:\vs2017SSDT /quiet
C:\vs2017SSDT\SSDT-Setup-ENU.exe /install INSTALLRS INSTALLIS INSTALLAS INSTALLVSSQL /log c:\vs2017SSDT\ssdtlog.txt /quiet
```

The commands listed above will start installation properly, but it will stuck in halfway.

## Scripts

`https://adatabasedevelopme7544.blob.core.windows.net/scripts/sample.ps1`

## Useful references

- [Azure DevTest Lab documentation](https://docs.microsoft.com/en-us/azure/lab-services/)
- [Azure DevTest Lab PowerShell reference](https://docs.microsoft.com/en-us/powershell/module/azurerm.devtestlabs/?view=azurermps-5.7.0#devtest_labs)
    - [PowerShell samples](https://docs.microsoft.com/en-us/azure/lab-services/samples-powershell)
- [VSTS topics related to Azure DevTest Labs](https://docs.microsoft.com/en-us/vsts/build-release/apps/cd/azure/deploy-provision-devtest-lab?view=vsts)
- [Deploy artifacts to VMs using PowerShell](https://blogs.msdn.microsoft.com/devtestlab/2017/12/07/using-powershell-to-deploy-devtest-lab-artifacts/)
- [DevTest Lab team blog](https://blogs.msdn.microsoft.com/devtestlab/)
- [PowerShell: how to get action list from certain provider](http://www.itprotoday.com/microsoft-azure/check-actions-available-azure-resource-providers)
- [Azure templates reference for DevTest Lab](https://docs.microsoft.com/en-us/azure/templates/microsoft.devtestlab/labs/virtualmachines)
- [Useful blog post about ARM template deployment](http://erleonard.me/azure/Azure-DevTestLabs-Deployment-Schedules/)
- [Download RDP files for Azure VM](https://docs.microsoft.com/en-us/powershell/module/azurerm.compute/get-azurermremotedesktopfile?view=azurermps-6.0.0)
- [Invite external user script in GitHub](https://github.com/ollij/PowerShell_Automating_ExternalUsers/blob/master/Demo-1-InviteUsers/Invite-ExternalUsers.ps1)

## Some toughts

VMs can be claimed or uncliamed via resource provider actions. Need to find some way to enroll a specific VM into auto-start policy. Also need to find some way to put student's email address into notification field of auto-shutdown policy.

## Auto-start of lab VM

Add following section into VM templates

```JSON
"tags": {
  "AutoStartOn": "true"
},
```

## Auto-shutdown of lab VM

Use following seciton of ARM templates

```JSON
{
    "$schema": "http://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": { },
    "variables": { },
    "resources": [
        {
            "apiVersion": "2017-04-26-preview",
            "name": "dingsdevtestlab/dingslabvm1/LabVmsShutdown",
            "type": "microsoft.devtestlab/labs/virtualmachines/schedules",
            "properties": {
                "status": "Enabled",
                "taskType": "LabVmsShutdownTask",
                "timeZoneId": "Eastern Standard Time",
                "dailyRecurrence": {
                    "time": "17:30"
                },
                "notificationSettings": {
                    "status": "Enabled",
                    "timeInMinutes": 30,
                    "webhookUrl": "https://sample.com/hooknew",
                    "emailRecipient": "user@sample.com"
                }
            }
        }
      ],
    "outputs": {}
}
```

## Auto-shutdown of Lab

Add following section into Lab templates

```JSON
{
  "apiVersion": "2017-04-26-preview",
  "name": "LabVmsShutdown",
  "type": "schedules",
  "dependsOn": [
    "[resourceId('Microsoft.DevTestLab/labs', parameters('newLabName'))]"
  ],
  "properties": {
    "status": "Enabled",
    "taskType": "LabVmsShutdownTask",
    "timeZoneId": "[string(parameters('timeZoneId'))]",
    "dailyRecurrence": {
      "time": "[string(parameters('labVmShutDownTime'))]"
    },
    "notificationSettings": {
      "status": "Enabled",
      "timeInMinutes": 30
    }
  }
},
{
  "apiVersion": "2017-04-26-preview",
  "name": "AutoShutdown",
  "type": "notificationChannels",
  "location": "[resourceGroup().location]",
  "properties": {
      "description": "This option will send notifications to the specified email address and/or webhook URL before auto-shutdown of virtual machines occurs.",
      "events": [
          {
              "eventName": "Autoshutdown"
          }
      ],
      "webHookUrl": "https://example.com/hook",
      "emailRecipient": "target@email.com"
  },
  "dependsOn": [
      "[resourceId('Microsoft.DevTestLab/labs', parameters('newLabName'))]"
  ]
},
```

## Auto-start policy of lab

```JSON
{
  "apiVersion": "2017-04-26-preview",
  "name": "LabVmAutoStart",
  "type": "schedules",
  "dependsOn": [
    "[resourceId('Microsoft.DevTestLab/labs', parameters('newLabName'))]"
  ],
  "properties": {
    "status": "Enabled",
    "taskType": "LabVmsStartupTask",
    "timeZoneId": "Eastern Standard Time",
    "WeeklyRecurrence": {
      "time": "08:30",
      "weekdays": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"]
    }
  }
},
```

## Import AzureAD module to Hosted 2017 agent

The Hosted 2017 agent only has AzureRM v5.1.1 pre-installed. The AzureAD module is missing.

We can't install modules inside Hosted 2017 environment. But we can import modules. Following is how to do that:

1. Save AzureAD module to local code repo:

   ```PowerShell
   PS> Save-Module -Name AzureAD -Path <path> -RequiredVersion 2.0.0.131
   ```

2. Add following snippet to our script:

   ```PowerShell
   $adModulePath = $PSScriptRoot + "\requiredModules\AzureAD\2.0.0.131\AzureAD.psd1"
   Import-Module -Name $adModulePath
   ```

3. `Git Push` and use it

## Assign VM to certain user while creating it

Use following snippets in ARM template of the VM:

```JSON
{
    "$schema": "https://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json",
    "contentVersion": "1.0.0.0",
    "parameters": { },
    "variables": { },
    "resources": [
      {
        "apiVersion": "2017-04-26-preview",
        "type": "Microsoft.DevTestLab/labs/virtualmachines",
        ...
        "properties": {
          ...
          "ownerObjectId": "8165d38f-367b-4b1b-9cfe-38534cb26485",
          "ownerUserPrincipalName": "ding.liu_outlook.com#EXT#@dingliuoutlook.onmicrosoft.com",
          ...
        }
      }
    ],
    "outputs": { }
    }
}
```

## Fetch VHD file into Azure Blob storage container from certain URL

Let's say:

- The VHD file is located at `https://www.example.com/file/disk.vhd`
- The storage account name is `storageAccountA`
- The blob container is `blobContainerB`

Use following PowerShell code to fetch the VHD file into the blob container:

```PowerShell
$storageContext = New-AzureStorageContext -StorageAccountName "storageAccountA" -StorageAccountKey "<PUT STORAGE ACCOUNT KEY HERE>"
Start-AzureStorageBlobCopy -AbsoluteUri "https://www.example.com/file/disk.vhd" -DestContainer "blobContainerB" -DestBlob "disk.vhd" -DestContext $storageContext
```

## Output build variables from PowerShell script and use it

1. In first PowerShell script, use following statement to assign value to a build variable

   ```PowerShell
   Write-Host "##vso[task.setvariable variable=buildVariable1]<SOME VALUE>"
   ```

2. In subsequent PowerShell script, use a parameter to get the value

   ```PowerShell
   Param(
       $parameter1
   )
   ```

   When setting the task, set the parameters field as: `-parameter1 $(buildVariable1)`

3. Example:
Create and output a variable named **scriptExeTime**.

   ```PowerShell
   ######################
   # This is first script
   ######################

   $currentDateTime = Get-Date

   Write-Host "This script is running at $currentDateTime."

   Write-Host "##vso[task.setvariable variable=scriptExeTime]$currentDateTime"
   ```

   Invoking following script with parameter field set as `-prevScriptExeTime $(scriptExeTime)`

   ```PowerShell
   #######################
   # This is second script
   #######################

   Param(
     $prevScriptExeTime
   )

   Write-Host "The previous script is running at $prevScriptExeTime."
   ```

## Ensuring user is logged in with an Azure AD global admin

Use following PowerShell script (running interactively, requires AzureAD module v2 and AzureRM module)

```PowerShell
[boolean]$isAzureAdGlobalAdmin = $false
do {
    # For now I still can't find a way to get the current account used to connect Azure AD directly.
    # So for safe and consistency, disconnect from Azure AD first
    Disconnect-AzureAD
    try {
        $context = Connect-AzureAD -TenantId $tenantId
    }
    catch { # An error will only be catched here when user cancel the login
        Write-Host "`nUser canceled login.`nAn Azure AD Global Admin is required to use this script. Stop executing.`n" -ForegroundColor Yellow
        throw "An Azure AD Global Admin is required to use this script. Stop executing." # Will stop executing the whole script
    }
    $loginEmailAddress = $context.Account.Id

    try {
        $azureAdUsers = Get-AzureADUser
    }
    catch [Microsoft.Open.AzureAD16.Client.ApiException] { # Can't get Azure AD users, not an Admin (most likely a guest)
        Write-Host "`nCurrent user is not an Azure AD Global Admin.`nPlease try again as an Azure AD Global Admin.`n" -ForegroundColor Yellow
        Continue
    }

    foreach ($azureAdUser in $azureAdUsers) {
        if ( $azureAdUser.OtherMails -contains $loginEmailAddress ) {
            $currentUser = $azureAdUser
        }
    }
    $currentMembership = Get-AzureADUserMembership -ObjectId $currentUser.ObjectId

    if ( $currentMembership.DisplayName -contains "Company Administrator" ) {
        # "Company Admin" in Azure AD PowerShell is "Global Admin" in Azure Portal
        $isAzureAdGlobalAdmin = $true
        Write-Host "`nSuccessfully connected to Azure AD as a Global Admin.`n" -ForegroundColor Yellow
    } else {
        Write-Host "`nCurrent user is not an Azure AD Global Admin.`nPlease try again as an Azure AD Global Admin.`n" -ForegroundColor Yellow
        Continue
    }
} until ( $isAzureAdGlobalAdmin )
```

## Get the RequiredResourceAccess from an Azure AD ServicePrincipal

1. From web GUI (Azure Portal), the RequiredResourceAccess can be retrieved at "Azure Active Directory", "App registrations", "The App itself", "Manifest", "requiredResourceAccess"

2. From PowerShell, the RequiredResourceAccess can be retrieved by

   ```PowerShell
   $azureAdApp = Get-AzureADApplication -ObjectId '<GUID>'
   $azureAdApp.RequiredResourceAccess | Format-List
   ```

## Set the RequiredResourceAccess for an Azure AD ServicePrincipal

The RequiredResourceAccess is a `Microsoft.Open.AzureAD.Model.RequiredResourceAccess` object. It has two properties:

- **ResourceAppId**: GUID
- **ResourceAccess**: an array of `Microsoft.Open.AzureAD.Model.ResourceAccess` objects

A `Microsoft.Open.AzureAD.Model.ResourceAccess` object also has two properties:

- **Id**: GUID
- **Type**: string, `Role` or `Scope`

So we can use following PowerShell script:

```PowerShell
$resAccess1 = New-Object -TypeName "Microsoft.Open.AzureAD.Model.ResourceAccess"
# Microsoft Graph application permissions: User.Invite.All
$resAccess1.Id = "09850681-111b-4a89-9bed-3f2cae46d706"
$resAccess1.Type = "Role"

$requiredResourceAccess = New-Object -TypeName "Microsoft.Open.AzureAD.Model.RequiredResourceAccess"
# Microsoft Graph (API) App
$requiredResourceAccess.ResourceAppId = "00000003-0000-0000-c000-000000000000"
$requiredResourceAccess.ResourceAccess = $resAccess1

# The ObjectId belongs to the Azure AD application for the service principal
Set-AzureADApplication -ObjectId '<guid>' -RequiredResourceAccess $requiredResourceAccess
```

## Output of ARM template deployment

The ARM template has an "outputs" section:

```JSON
{
    "$schema": "https://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": { },
    "variables": { },
    "resources": [ ],
    "outputs": {
        "varA": {
            "type": "string",
            "value": "valueA"
        },
        "varB": {
            "type": "string",
            "value": "valueB"
        }
    }
}
```

After a successful deployment, it will generate an output JSON object with following value:

> `{"varA":{"type":"String","value":"valueA"},"varB":{"type":"String","value":"valueB"}}`

If we give it a name in the "Deployment outputs" field, such as `varOutputs`, we can use it in subsequent tasks, like this:

![image.png](.attachments/image-27137676-342c-4b9a-9129-761a10e31d47.png)

For example, let's assume there is a subsequent PowerShell script task:

```PowerShell
param (
    [string] $paramOutputs
)

Write-Output "The output of the previous ARM template is:`n"

# we pipe it to Format-List just to make it easier to read 
ConvertFrom-Json -InputObject $paramOutputs | Format-List
```

We can pass the `varOutputs` JSON object to the PowerShell task:

![image.png](.attachments/image-390531d9-9126-4c4f-8d7d-7910640f1603.png)

> One pitfall here: the `varOutputs` must be surrounded with **single quotes**, otherwise the JSON string can't be parsed

In VSTS console, the result of the PowerShell script task is:

![image.png](.attachments/image-27f5accb-e416-4a5b-9097-cacf6f4b76b3.png)

## Use latest version of AzureRM PowerShell module in VSTS (Hosted 2017 Agent)

The available built-in versions for AzureRM PowerShell tasks are `2.1.0`, `3.8.0`, `4.2.1` and `5.1.1`. However we need AzureRM version 6.1.0 and above, because we need the parameters `-TagName` and `-TagValue` in `Get-AzureRMResouce` cmdlet.

I found [a work around][update-azure-ps-vsts-so] from StackOverflow:

1. Put a vanilla PowerShell task before AzureRM PowerShell tasks, set it as **Inline Script**, use following code snippet:

   ```PowerShell
   Install-PackageProvider -Name NuGet -Force -Scope CurrentUser
   Install-Module -Name AzureRM -RequiredVersion 6.2.1 -Force -Scope CurrentUser -AllowClobber
   ```
![image.png](.attachments/image-dcccbc04-3fee-4f59-855a-a27d118a3ba7.png)

1. Use AzureRM PowerShell tasks as usual, but set **Preferred Azure PowerShell Version** as `6.2.1`

![image.png](.attachments/image-32b67930-25c3-4044-b98d-4563e85f7962.png)

[update-azure-ps-vsts-so]: https://stackoverflow.com/a/50739203