In order for this module to work, the operators credentials must be provided to the Active Directory in order to perform the password reset operation.

This can happen in one of two ways;

1. If Kerberos delegation is correctly configured, the FIM portal can pass the user's Kerberos ticket to the domain controller. This results in a single-sign on experience.
2. Otherwise, the user must authenticate directly to the domain controller using explicitly provided credentials.

Option 2 results in a credential prompt when the user tries to reset a password. This can be forced through the [[alwaysPromptForAdminPassword setting|Configuration file reference]], but is also the default behaviour when Kerberos authentication fails.

If you want to ensure that user's don't receive a password prompt you must correctly configure Kerberos for the MIM portal. Getting Kerberos working for the MIM portal is beyond the scope of this guide (there are many detailed blog posts and TechNet articles out there). However, once you have it working, you can run the following script to perform the appropriate delegation.

### ~~~ WARNING ~~~
_Delegating to the Active Directory can be a security issue. Do not enable delegation unless you are understand the implications of doing so, and that you are sure that the directory and privileged users are protected against impersonation threats_

#### Script
```powershell
$userToDelegateTo = "idm-us-fim-iis" # <- Add your IIS app pool account for the SharePoint farm here
$domain = Get-ADDomain
$user = Get-ADUser $userToDelegateTo -Properties "msDS-AllowedToDelegateTo"

$spns = @()
$spnsToAdd = @()

#// Get all domain controllers in the current domain
Get-ADDomainController -Filter * | % {

    #// Construct SPNs (an example for ldap SPN)
    $spns += "ldap/{0}" -f $_.Name
    $spns += "ldap/{0}" -f $_.HostName
    $spns += "ldap/{0}/{1}" -f $_.HostName,$domain.NetBIOSName

    #// Check if SPN should be added
    foreach($service in $spns){
        if ($user.'msDS-AllowedToDelegateTo' -inotcontains $service){
            "ADDING: {0}" -f $service
            $spnsToAdd += $service
        }
    }

    $spns = @()

}

#// Add missing SPNs
if ($spnsToAdd.Count -gt 0){
write-host "msDS-AllowedToDelegateTo"  $spnsToAdd 
    Set-ADObject $user -Add @{ "msDS-AllowedToDelegateTo" = $spnsToAdd }
}
```
<sup>(from [server fault](http://serverfault.com/questions/715852/is-there-an-easy-way-to-set-up-active-directory-constrained-delegation-for-all-d/716109))</sup>

This script will;

1. Enumerate all domain controllers in the domain
2. Create a constrained delegation entry for the IIS application pool account that allows the delegation of credentials to LDAP/domaincontroller

When correctly configured, the `delegation` tab of the service account should appear similar to what is shown below.

![](https://github.com/lithnet/resourcemanagement-ui-assistedpasswordreset/wiki/images/delegation.PNG)

Please note, that if new domain controllers are added to the domain at a later date, the script will need to be re-run.
