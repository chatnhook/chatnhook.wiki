CircleCI supports sending webhooks when your build completes.    
More information can be found [here](https://circleci.com/docs/1.0/configuration/#notify).   
Add the following to `circle.yml`
```yaml
notify:
  webhooks:
    - url:  https://your.bot.url/circleci
```

**Make sure you have /circleci on the end of your url**

The circleci config looks like the following:
```yaml
circleci:
  enabled: true
```