## Installing on ubuntu:
`sudo snap install packer`

## Installing on Mac:
`brew install packer`


## To authenticate with Azure, packer requires 4 parameters as below:
1. subscription id, which can be found under the **subscriptions** tab.
2. tenant (directory) id, which can be found under **azure active directory** tab.
3. client id, create an app under **azure active directory >> app registration >> create app** and get id.
4. client secret, create a secret under the above app.


### This is not enough, you need to provide access to the app of a resource group/subscription group.
* For this, go under **subscription tab >> IAM >> Add >> Add role assignment**
* Choose role as **contributor** and in **select** tab, type in the name of app as Azure will not provide in the drop down (poor microsoft!).
* Keep the **assign access** to tab as-is: Azure AD user, group or service principal.

**You're done!**

Ready for first packer script to create Windows VM on Azure?
https://github.com/vineetps/packer/blob/master/azure/windows-nofancy.json