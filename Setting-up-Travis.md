TravisCI supports sending webhooks when your build completes.    
More information can be found [here](https://docs.travis-ci.com/user/notifications/#Configuring-webhook-notifications
).   
Add the following to `.travis.yml`
```yaml
notifications:
  webhooks: https://your.bot.url/travis
```
**Make sure you have /travis on the end of your url**   


The travis config looks like the following:
```yaml
travis:
  enabled: true
  notify_branches:
    - master
  results:
    - Passed
    - Fixed
    - Broken
    - Failed
    - Still Failing
    - Errored
```