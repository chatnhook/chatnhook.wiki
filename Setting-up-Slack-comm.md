Add the **Incoming Webhooks** integration or click [here](https://my.slack.com/services/new/incoming-webhook/) to add it.   
   
Use the following configuration under **Integration Settings**.   

**Channel**:  pick the channel to publish events to

   
The slack config looks like the following:
```yaml
slack:
  enabled: true
  hook_url: "slack_webhook_here"
```
Replace `slack_webhook_here` with your slack webhook url.


