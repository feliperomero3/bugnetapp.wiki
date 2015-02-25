## Windows Authentication

To configure windows authentication you will need to perform the following steps: 

1. Log into your BugNET installation as the admin account
2. Add a new user in the format DOMAIN\username that you wish to be the admin and add them to the super users role.
3. Change the authentication in the web.config to windows authentication
```xml
<authentication mode="Windows"/> 
```
4. In IIS 6.0 (Windows Server 2003 & XP): Edit the configuration for the virtual directory, uncheck anonymous access and make sure windows authentication is checked.

[[images/AuthenticationMethods1.gif]]

5. In IIS7 (Vista and Windows Server 2008): Make sure that anonymous authentication is set to disbled and windows authentication is set to enabled.

[[images/Vista-VDIR-AuthSettings.png]]

Visit the application with the logged on domain user that you created earlier and you should have admin access now.

## Configuring Active Directory

To enable seamless creation of users from Active Directory or Windows SAM when they visit the application then you will need to perform these additional steps.

1. Log into the BugNET issue tracker as an administrator
2. Goto the Administration -> Application Configuration -> Authentication Settings section.
3. Set your User Account Source, Active Directory or Windows SAM
4. Enter your domain without the suffix in the Domain field. i.e For MyDomain.org you would enter MyDomain
 Note: If your domain needs authentication to lookup users enter the username and password in the proper fields
5. Locate the AuthenticationModule http module tags in the web.config and uncomment it.
```xml
<httpModules>
	  <!-- BugNET HttpModules -->
	  <add name="AuthenticationModule" type="BugNET.HttpModules.AuthenticationModule, BugNET.HttpModules.Authentication" />
</httpModules>

<system.webServer>
    <modules>
      <!-- BugNET HttpModules -->
      <add name="AuthenticationModule" type="BugNET.HttpModules.AuthenticationModule, BugNET.HttpModules.Authentication" />
    </modules>
</system.webServer>
```