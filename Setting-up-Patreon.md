Go to [here](https://www.patreon.com/portal/registration/register-webhooks).    

In **Create a new webhook by pasting your URL here** enter the following: `https://your.bot.url/patreon`.   
In this case the `/patreon` tells chat 'n' hook that the webhooks are coming from patreon.   
**Make sure you have `/patreon` on the end of your url**   
   
The patreon config looks like the following:   
```yaml
patreon:
  enabled: true
```