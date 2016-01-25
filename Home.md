Welcome to the open-xamoom wiki!


***
**If you are looking for the information about howto develop stuff on the commercial xamoom CMS please go to [xamoom.github.io](http://xamoom.github.io).**
***

open xamoom consists of an open source Google AppEngine API backend, which you cna deploy to Google AppEngine and use as the backend for the Wordpress plugin and Apps included in this repository. The backend included here uses simple CSV files to manage spots, markers, content and all other informations. It is designed to be used on any CMS you would to use to manage your content, spots and the relations by them. IT is also designed to be multilingual.

# Howto get this running
## Backend
All files of the backend are found in the AppEngineApp folder.
* Just setup a Google AppEngine Project following the instructions by Google.
* Enter your app Id to app.yaml (replace <YOUR-APP-ID>).
* Change the the base_url path in config.py to match your app Id (replace <YOUR-APP-ID>).
* Deploy that to Google AppEngine following the instructions by Google.
## Wordpress Plugin
All files of the backend are found in the WordpressPlugin folder.
* Change the the api_endpoint path in includes/class-xamoom.php to match your app Id (replace <YOUR-APP-ID>).
* * `$this->api_endpoint = 'https://<YOUR-APP-ID>.appspot.com/_ah/api/xamoomIntegrationApi/v1/';`
* Deploy to a Wordpress installation of your choice.
## Android App
Todo
##iOSApp
Todo

## Develop stuff on the integration API
The integration API can be used to develop integrations into any CMS or website. If you want to develop your own integrations just follow this guide.

## 

