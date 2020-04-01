# Initial Configuration
The Azure Function needs to interact with the **Microsoft Graph API** to create Teams meetings. In an Azure AD tenant, the interaction between applications is managed via *App Registrations* and *API Permissions*.

## Create the App Registration for the Function App
To create an **App Registration** for the Azure Function, you can use several methods: Azure CLI, Powershell, Azure Portal to name a few.
In this section we'll show you how to create an *App Registration* with all the required permissions using the **Azure CLI**. You don't have to install any tool on your machine, as the *Azure CLI* is available via the **Cloud Shell** in the *Azure Portal*.

Connect to the **Azure Portal** using a **Global Administrator** account: https://portal.azure.com.
Near the top right corner, you'll find the _Cloud Shell_ icon:

![Cloud Shell Icon](https://github.com/saguar/TeamsMeetingsBooking/blob/master/Wiki/images/cloudshell_icon.png)

Click on the _Cloud Shell_ icon to open it. If this is the first time you open the Cloud Shell, you'll be prompted to create a _Storage Account_. Select _Powershell_ as the Cloud Shell environment.
Once the Cloud Shell is fully loaded, you should see something like this:

![Cloud Shell](https://github.com/saguar/TeamsMeetingsBooking/blob/master/Wiki/images/cloudshell.JPG)

To create an _App Registration_, run the following command in the _Cloud Shell_
```
az ad app create --display-name "Meetings Manager Function"
```
From the output of the command, take note of the `appId`, you'll need it in the following commands.
Now we have an _App Registration_ and need to set correct permissions on it. 
Set the app as a _Public Client_:
```
az add app update --id appId --set publicClient=true
```
Add Microsoft Graph API required permissions. Note that all the guids in the following command are FIXED. You have only to replace the `appId`:
```
az add app permission add --id appId --api 00000003-0000-0000-c000-000000000000 --api-permissions a65f2972-a4f8-4f5e-afd7-69ccb046d5dc=Scope e1fe6dd8-ba31-4d61-89e7-88639da4683d=Scope
```
Grant the permissions:
```
az ad app permission admin-consent --id appId
```

## Create a Power User
The Azure Function needs a _Power User_ to interact with the Microsoft Graph API. You can create an Azure AD User with the Azure CLI.

To create a user, run the following command in the _Cloud Shell_:
```
az ad user create --display-name "Teams Meetings Manager" --user-principal-name "meetings-manager@yourtenantname.onmicrosoft.com" --password "ComplexPassword.123!"
```
Replace `yourtenantname` with the REAL name of your Azure AD tenant.
**Please note that you have to assign the user a license that includes Microsoft Teams.**

Take note of the _UPN_ (UserPrincipalName) and of the _password_ of the created user, you'll need those info when deployng the **ARM template** (_Coming Soon..._).

At this point, you should have the following info:
 - AppId (aka ClientId)
 - User Principal Name
 - User Password

## Deploy required resources
You can deploy all the required resources and configuration clicking the button below. You'll be redirected to the Azure Portal and asked for additional info such as resource names, AppId, User UPN and User Password.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fsaguar%2FTeamsMeetingsBooking%2Fmaster%2FARM%2520Template%2Fazuredeploy.json)

## Deploy Azure Function Code
You can deploy the Azure Function directly from Visual Studio or Visual Studio Code.
