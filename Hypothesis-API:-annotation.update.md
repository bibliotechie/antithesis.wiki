Tracking issue: https://github.com/bibliotechie/antithesis/issues/13

## What it does
A `PATCH` (or `PUT`, which is deprecated in this case) request to `/annotations/{id}` modifies an existing annotation with the given id.

## Do we need it?
We certainly don't need it for MVP. We also should discuss whether this feature is desirable at all, since modifying annotations could easily open the door for malicious behavior, depending on the moderation model.

## What it looks like
Not yet recorded; for now, just look at [the official API docs](https://h.readthedocs.io/en/latest/api-reference/v1/#tag/annotations/paths/~1annotations~1{id}/patch).