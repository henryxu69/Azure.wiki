# Naming Conventions

## PowerShell script filenames, function names

PowerShell script files should be named as `Verb-Noun`. The `Noun` part should be singular, such as `Invite-LabUser` instead of `Invite-LabUsers`. The file name should use Pascal case (a subset of Camel Case where the first letter is capitalized), such as `Assign-UserRole`.

Currently, We are planning to create (or created) following PowerShell scripts:

- `Invite-LabUser.ps1`
- `Assign-UserRole.ps1`
- `Assign-VmOwnership.ps1`
- `Modify-LabVM.ps1`
- `Get-RdpFile.ps1`
- `Send-RdpEmail.ps1`
- `Remove-UserRole.ps1`

## Variable names

- Variable names in PowerShell scripts should use Camel Case with the first letter in lowercase, such as `$invitedLabUser`
- Constants names in PowerShell scripts should use all uppercase, the words should be separated with underscore, such as `AZURE_SUBSCRIPTION_ID` (for more information about constants in PowerShell, take a look at [this StackOverflow question][stackoverflow-ps-constant-qa])

[stackoverflow-ps-constant-qa]: https://stackoverflow.com/questions/2608215/does-powershell-support-constants