Tracking issue: https://github.com/bibliotechie/antithesis/issues/24

## What it does
A `GET` request to `/profile` returns profile information for the user who made the request.

## Do we need it?
The client makes requests to this endpoint even when logged out, and the response all seems like things that are reasonable for the client to need to know. It looks like yes, this will be required in some form for a MVP. For now, the MVP version of this endpoint has a [separate tracking issue for MVP portions](https://github.com/bibliotechie/antithesis/issues/35).

## What it looks like
Recorded from a page load while logged out.

Params: None.

Response:
```
{
  "JSON": {
    "userid": null,
    "authority": "hypothes.is",
    "groups": [
      {
        "name": "Public",
        "id": "__world__",
        "public": true
      }
    ],
    "features": {
      "client_preact_annotation": true,
      "embed_cachebuster": false,
      "client_display_names": false
    },
    "preferences": {}
  }
}
```