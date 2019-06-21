**Configuration :**

**Note : As of now we are only supporting for Confluence self hosted (server) instance. We are planning to give support for confluence cloud instance in future.**


After successful installation of "Confluence Page Updater" plugin, you will find two entries available on the Workflow/Hooks page in the repository configuration/settings management page.


![](https://github.com/kelvin4atlassian/confluence-page-updater/blob/master/doc-images/Pre-hook.PNG)

**Pre-receive hook** is used to check specified space for confluence. If space will not available it will reject your push.


![](https://github.com/kelvin4atlassian/confluence-page-updater/blob/master/doc-images/post-hook.PNG)

Post hook will be execute in async. This hook will update/create actual content of specified confluence page. When you are going to enable this hook it will ask for following information:

![](https://github.com/kelvin4atlassian/confluence-page-updater/blob/master/doc-images/post-hook-config.PNG)

1. Confluence url : It is an base URL of self hosted confluence instance.
2. 

