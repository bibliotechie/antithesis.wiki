Tracking issue: https://github.com/bibliotechie/antithesis/issues/16

## What it does
A `GET` request to `/groups` returns the list of groups corresponding to the given query. Not to be confused with [[group.read|Hypothesis API: group.read]].

## Do we need it?
The MVP doesn't need groups as a feature, but either the server needs to implement some form of this endpoint or the client needs to have calls to it removed. Right now the planned strategy is to implement a static response. For now, the MVP version of this endpoint has a [separate tracking issue for MVP portions](https://github.com/bibliotechie/antithesis/issues/33).

## What it looks like
This is from a page load request while logged out.

Params:
```
{
  "Query String": {
    "document_uri": "https://web.hypothes.is/blog/100000-annotations/",
    "expand": [
      "organization",
      "scopes"
    ]
  }
}
```

Response:
```
{
  "JSON": [
    {
      "id": "__world__",
      "groupid": null,
      "name": "Public",
      "organization": {
        "id": "__default__",
        "default": true,
        "logo": "https://hypothes.is/organizations/__default__/logo",
        "name": "Hypothesis"
      },
      "public": true,
      "scoped": false,
      "type": "open",
      "scopes": {
        "enforced": false,
        "uri_patterns": []
      },
      "links": {
        "html": "https://hypothes.is/groups/__world__/public"
      }
    }
  ]
}
```
