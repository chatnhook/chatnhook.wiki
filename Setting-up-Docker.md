Login to the docker hub.   
Pick the repo you want to add the webhook to.   
In the menu you see Webhooks, click on it.   
Enter a name and enter `https://your.bot.url/docker` as url.   
**Make sure you have /docker on the end of your url**   
   
The patreon config looks like the following:   
```yaml
docker:
  enabled: true
```
