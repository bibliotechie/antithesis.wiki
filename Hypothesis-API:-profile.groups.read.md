Tracking issue: https://github.com/bibliotechie/antithesis/issues/25

## What it does
A `GET` request to `/profile/groups` returns an array of groups the user who made the request is a member of.

## Do we need it?
It is used by the client, even when logged out (though only barely). Easiest thing to do for MVP would be a minimal, static response. If we rely on groups as a backend or implement them as a feature, a more thorough implementation will be needed in the future. For now, the MVP version of this endpoint has a [separate tracking issue for MVP portions](https://github.com/bibliotechie/antithesis/issues/34).

## What it looks like
Recorded from a page load while logged out.

Params:
```
{
  "Query String": {
    "expand": [
      "organization",
      "scopes"
    ]
  }
}
```

Response: `[]`

See also: [the official API docs](https://h.readthedocs.io/en/latest/api-reference/v1/#tag/profile/paths/~1profile~1groups/get).