## Installation
Browse to the repository you want to add, and click on settings in the menu.    
   
In the left menu choose **Service Hooks**.   
Then click on **Add Web-Hook**.

Under **URL** enter the following: `https://your.bot.url/scrutinizer`.   
In this case the `/scrutinizer` tells chat 'n' hook that the webhooks are coming from scrutinizer.   
**Make sure you have `/scrutinizer` on the end of your url**   

Last one, click **Add Webhook**

The scrutinizer config looks like the following:   
```yaml
scrutinizer:
  enabled: true
  events:
    - inspection.created
    - inspection.completed
    - inspection.canceled
    - inspection.failed
  notify_branches:
    - master
```   

