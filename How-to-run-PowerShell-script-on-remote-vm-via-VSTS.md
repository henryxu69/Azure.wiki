# Run PowerShell script on remote vm via VSTS

## 1. Configure WinRM with ARM templates


[Visual Studio Geeks - Configure WinRM with ARM templates](https://www.visualstudiogeeks.com/blog/DevOps/Configure-winrm-with-ARM-template-in-AzureDevTestLab-VM-deployment-using-PowerShell-artifact)

## 2. How to run powershell scripts on remote vm with local arguments.

a. Setup session option to skip certificate check.
$so = New-PSSessionOption -SkipCACheck -SkipCNCheck -SkipRevocationCheck


b. Invoke remote session with `$command` and `-argumentlist ($arg1, $arg2)`.

```PowerShell
Invoke-Command -ComputerName server01 -UseSSL -SessionOption $so -Credential $credential -ScriptBlock $command -argumentlist ($arg1, $arg2)
```

c. Prepare commands block and pass local arguments.

Put **;** at the end of each command and put **\`** at the end of each line in `$command`. No space between ; and \`.
Local arguments will be passed into `$command` **in order**. 
In this case, 
 $arg1 --> $remote_arg1
 $arg2 --> $remote_arg2.

 ```PowerShell
$command = {`
param(`
	$remote_arg1,`
	$remote_arg2, `
)`
write-host "#### Inside $env:computername ####";`
write-host "$remote_arg1, $remote_arg1";`
}
 ```
##3. Access deny "issue".
Just in case you hit the following issue.

 ```PowerShell
##[error]Connecting to remote server xxx failed with the following error message : 
##Access is denied. For more information, see the about_Remote_Troubleshooting Help topic.
 ```
 Run following command with admin privilege on target machine and grant user the full permission. And try again.

```PowerShell
Set-PSSessionConfiguration -ShowSecurityDescriptorUI -Name Microsoft.PowerShell
 ```
If above command works, go through [Use PowerShell to Set Security Permissions for Remoting
](https://blogs.technet.microsoft.com/heyscriptingguy/2010/11/18/use-powershell-to-set-security-permissions-for-remoting/) and modify the script in pipeline. Or take **Set-PSSessionConfig.ps1** as a reference.
