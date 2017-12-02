To add a WebHook, access the Integrations tab of your project Settings, click on "Add channel" and select "WebHook" from the list.

## Installation
Browse to the repository you want to add, and click on settings in the menu.    
   
In the menu on top, click on **Integrations**
Then click on **Add integration**.   
   
A popup shows, click on **WebHook**.   
   
Under **Endpoint Address** enter the following: `https://your.bot.url/codacy`.   
In this case the `/codacy` tells chat 'n' hook that the webhooks are coming from scrutinizer.   
**Make sure you have `/codacy` on the end of your url**   

Last one, click **Save**

The codacy config looks like the following:   
```yaml
codacy:
  enabled: true
```   

