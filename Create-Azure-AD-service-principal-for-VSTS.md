# Create Azure AD service principal for Azure AD

With web GUI from VSTS, we can easily create Azure AD service principals. But those service principals by default only have "Contributor" role at the scope of whole subscription. If you need to grant "Owner" role to the service principal, at the scope of either whole subscription, or specific resource group(s), we can use PowerShell created by Marco Mansi:

- Marco Mansi's [blog post](https://bit.ly/2J1bMd2)
- and [GitHub repo](https://bit.ly/2kzRDff)
