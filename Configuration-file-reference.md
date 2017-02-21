The assisted password reset module provides the ability to customize its behaviour and appearance using the SharePoint web.config configuration file.

The SharePoint web.config file must have the `<lithnetAssistedPasswordReset>` configuration section added to it in order to configure the module.

In the `<configSections>` element, the following line needs to be added
```xml
<section name="lithnetAssistedPasswordReset" type="Lithnet.ResourceManagement.UI.AssistedPasswordReset.AppConfigurationSection, Lithnet.ResourceManagement.UI.AssistedPasswordReset"/>
```
Then the following section can then be added in the body of the web.config file. Note any of the parameters can be excluded, in which case, each setting will default to the value shown below.
```xml
<lithnetAssistedPasswordReset alwaysPromptForAdminPassword="false"
                              allowSpecifiedPasswords="true"
                              objectSidAttributeName="ObjectSID"
                              searchAttributeName="ObjectID"
                              displayAttributes="DisplayName,AccountName,Domain"
                              showNullAttributes="false"
                              generatedPasswordLength="8"
                              allowPasswordPromptFallback="true"
                              forcePasswordChangeAtNextLogon="false"
                              passwordChangeAtNextLogonSetAsDefault="true"
                              allowedPasswordCharacters="ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnpqrstuvwxyz0123456789@#()*&amp;$!"
                              unlockAccountSetAsDefault="true"
                              showUnlockAccount="true"/>
```
## Parameter definition

### alwaysPromptForAdminPassword
This value determines if the person performing the password reset will always be prompted for their credentials before the password reset can take place. By default, this value is false, however additional configuration is required to [[enable single-sign on|Configure Kerberos delegation]] to avoid password prompts.

### allowSpecifiedPasswords
This value determines if the operator can specify a password for the user. If this value is set to false, then only randomly generated passwords can be used. By default, this value is true, allowing either randomly generated or specified passwords to be used.

### objectSidAttributeName
This is the name of the attribute that contains the target's Active Directory SID. This should not be changed from the default of ObjectSID.

### searchAttributeName
This is the name of the attribute passed in using the `id` URL parameter from the RCDC. By default this is `ObjectID`, and we recommend not changing this value.

### displayAttributes
A comma-separated list of attribute system names to display in the user interface. By default, Display Name, Account Name, and Domain appear. 

### showNullAttributes
Indicates that the module should display the values of all attributes listed in `displayAttributes`. By default, any attributes that are null are ignored and not rendered in the UI

### generatedPasswordLength
Specifies the number of characters in the randomly generated password. By default, this will be 8. 

### allowPasswordPromptFallback
If set to false, this will stop the module from prompting for explicit credentials if Kerberos authentication against the domain fails. This can occur when Kerberos constrained delegation has not been set up correctly. By default, this is set to true, allowing the module to prompt for credentials.

### forcePasswordChangeAtNextLogon
When set to true, the module will always force the user to change their password at the next logon. The operator will be unable to change this option. By default, this is set to false, allowing the operator to determine if the password should be changed on next logon.

### passwordChangeAtNextLogonSetAsDefault
This setting determines if the "Force user to change password on next logon" check box is ticked by default. 

### allowedPasswordCharacters
This setting allow you to override the list of characters used to generate random passwords. If not specified, the value defaults to

`ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnpqrstuvwxyz0123456789@#()*&$!`

### showUnlockAccount
This setting determines if the "Unlock account" check box is visible on the page. If not specified, check box is visible.

### unlockAccountSetAsDefault
This setting determines if the "Unlock account" check box is ticked by default. If not specified, check box is ticked by default.
