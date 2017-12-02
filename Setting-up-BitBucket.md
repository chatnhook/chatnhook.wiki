## Installation
Browse to the repository you want to add, and click on settings in the menu.    
   
In the left menu choose **Webhooks**.   
Then click on **Add webhook**.

Under **URL** enter the following: `https://your.bot.url/bitbucket`.   
In this case the `/bitbucket` tells chat 'n' hook that the webhooks are coming from bitbucket.   
**Make sure you have `/bitbucket` on the end of your url**

  
Last and final: **Triggers** -> **Choose from a full list of triggers** and select the events you want.   

Last one, click **Save**

The bitbucket config looks like the following:   
```yaml
  bitbucket:
    enabled: true
    token: ''
```   
The `token` is used for api communication. You don't need to supply a token, but you will hit the rate limits of bitbucket quite fast.
