**Configuration :**

**Note : As of now we are only supporting for Confluence self hosted (server) instance. We are planning to give support for confluence cloud instance in future.**


After successful installation of "Confluence Page Updater" plugin, you will find two entries available on the Workflow/Hooks page in the repository configuration/settings management page.

**Pre-receive hook** is used to check specified space for confluence. If space will not available it will reject your push.
![](https://github.com/kelvin4atlassian/confluence-page-updater/blob/master/doc-images/Pre-hook.PNG)



**Post receive  hook** will be execute in async. This hook will update/create actual content of specified confluence page. 
![](https://github.com/kelvin4atlassian/confluence-page-updater/blob/master/doc-images/post-hook.PNG)

***


When you are going to enable post receive  hook it will ask for following information:
![](https://github.com/kelvin4atlassian/confluence-page-updater/blob/master/doc-images/post-hook-config.PNG)

1. **Confluence URL :** It is an base URL of self hosted confluence instance.
2. **Username :**  Username of confluence user.
3. **Password :**  Password of confluence user.

**Notes :** 
* If these information will wrong then you will not able to enable post receive hook.
* If post receive hook will not enabled then this plugin want work, So make sure these information will correct.
* Most important thing is provide username and password of user who is having rights of access confluence space and create/update pages, otherwise content will get updated/created.