Tracking issue: https://github.com/bibliotechie/antithesis/issues/10

## What it does
A `GET` request to `/annotations/{id}` fetches the annotation with that id.

## Do we need it?
This endpoint isn't as important as it looks, since in practice most annotations seem to be retrieved directly through the [[/search|Hypothesis API: search]] API. In fact, I personally haven't seen this endpoint used yet (though it surely is somewhere). It's possible this could be used as a simpler version of search that's useful for development, but in terms of our need for it, it's very low priority.

## What it looks like
Hasn't been observed yet, so for now, use [the official API documentation](https://h.readthedocs.io/en/latest/api-reference/v1/#tag/annotations/paths/~1annotations~1{id}/get).