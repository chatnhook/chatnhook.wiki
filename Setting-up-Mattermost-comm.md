Add the **Incoming Webhooks** integration 

Use the following configuration under **Integration Settings**.   

**Channel**:  pick the channel to publish events to

   
The mattermost config looks like the following:
```yaml
mattermost:
  enabled: false
  webhook_url: 'Mattermost_webhook_url'
  channel: 'test'
  bot_name: 'Bot'
```
Replace `Mattermost_webhook_url` with your mattermost webhook url.


