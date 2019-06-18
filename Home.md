# **About**

Are you still updating your confluence page content manually ? Then here is a solution to automate your stuff. "Confluence Page Updater" plug in is providing a feature to update your confluence page automatically when you commit and push your page on bitbucket repository.

This plugin is summoned to give to repository administrator an opportunity to add following hooks without writing them in Java:

* Post Receive
* Pre Receive

With "Confluence Page Updater" plugin, it is possible to use as hook and update your specified confluence page content. If page will not created then it will automatically create a page (under specified space with specified page title) with file data .

For updating specified page in specific space you need to add following structure in starting of your file :
 
`{	"spaceKey":<space_key>,
	"title":<page_title>,
	"parentPageTitle":<parent_page_title>}`

* **spaceKey**(required)         : A space key which contains your page or to be create your page.
* **title **(required)           : A page title to identify a page to be updated/created.
* **parentPageTitle **(optional) : This is an optional parameter. If you page is a child of another page then this should be 
                             pass. This is a title of **immediate parent** page under your child page contains.
