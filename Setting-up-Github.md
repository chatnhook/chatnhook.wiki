## Intro
The github config looks like the following:   
```yaml
  github:
    enabled: true
    secret: '' 
    token: ''
    scripts:
      push:
        - python /path/to/script.py
    notify_branches:
      - master

    disabled_events: # Allow all but those here
      - create
    notify_events: # Deny all but those here
      - push
      - commit_commment
      - watch
```   
The `secret` is the secret key in the github webhook. For more info see Setting up Github.   
The `token` is used for api communication. You don't need to supply a token, but you will hit the rate limits of github quite fast. You can generate a token [here](https://github.com/settings/tokens), no need to check any checkboxes, public access is good enough.

