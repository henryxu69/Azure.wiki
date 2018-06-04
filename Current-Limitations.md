# Current Limitations

1. Creation and customization of golden image VM are not fully automated.

    1. The installation of SQL Server Data Tools (SSDT) for Visual Studio 2017 is NOT automated yet
    2. The installation of Acrobat Reader is automated
    3. The installation of 7-Zip Archiver is automated
    4. The creation of certain folder, file, and desktop short-cuts can be automated
    5. The modification of Windows Firewall policy, Windows Auto-Update policy, and time zone settings can be automated

2. Export of VHD file from golden image VM is not automated

3. Pipeline for removing users from DevTest Lab and deleting associated lab VM(s) is not implemented

4. Pipeline for modify existing lab VM(s) not implemented

5. Backup solution for lab VMs is not implemented

6. Lab VM naming pattern needs improving

7. Currently, only one custom image allowed in the lab

8. Currently, only one lab VM allowed per user

9. Message in lab user invitation email can't be customized for now

10. An Azure AD user account with owner role of the DevTest Lab is required, when inviting user and assigning lab user role to invited user