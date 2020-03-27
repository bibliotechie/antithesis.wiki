Tracking issue: https://github.com/bibliotechie/antithesis/issues/30

## What it does
A `GET` request to `/links` appears to return a dictionary of links used by the client. Note that this API endpoint does not appear to be documented anywhere upstream, but was observed in practice. The [[API index|Hypothesis API: index]] does list it, describing it as "URL templates for generating URLs for HTML pages".

## Do we need it?
The client appears to always use this. Our options for MVP are to implement it, or to modify the client so it figures this information out for itself (since these links are no longer external). Normally we opt to preserve the API, but the fact this isn't part of the documented API gives more room to decide.

## What it looks like
From a page load while logged out.

Params: None.

Response:
```
{
  "JSON": {
    "account.settings": "https://hypothes.is/account/settings",
    "forgot-password": "https://hypothes.is/forgot-password",
    "groups.new": "https://hypothes.is/groups/new",
    "help": "https://hypothes.is/docs/help",
    "oauth.authorize": "https://hypothes.is/oauth/authorize",
    "oauth.revoke": "https://hypothes.is/oauth/revoke",
    "search.tag": "https://hypothes.is/search?q=tag:\":tag\"",
    "signup": "https://hypothes.is/signup",
    "user": "https://hypothes.is/u/:user"
  }
}
```