Add the **Incoming Webhooks** integration or click [here](https://my.slack.com/services/new/incoming-webhook/) to add it.   
   
Use the following configuration under **Integration Settings**.   

**Channel**:  pick the channel you send webhooks from or use all.
**Trigger word(s)**: Up to you   
**URL(s)**: `https://your.bot.url/slack`   
**Token**: Recommend to use prefilled token.   
   
The rest is entirely up to you to configure (label, name, picture, etc)
**Make sure you have `/slack` on the end of your url**   
   
The slack config looks like the following:
```yaml
slack:
  enabled: true
  token: "your_outgoing_hook_token"
```
Replace `your_outgoing_hook_token` with the token.


