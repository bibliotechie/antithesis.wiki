Tracking issue: https://github.com/bibliotechie/antithesis/issues/14

## What it does
A `PUT` request to `/annotations/{id}/hide` (from an authenticated group moderator for the group the given annotation is a part of) hides that annotation. What exactly is meant by "hides" here is not yet clear to me.

## Do we need it?
It's not necessary for MVP. It would likely be useful for moderation purposes, but [[annotation.delete|Hypothesis API: annotation.delete]] could be used for a similar purpose and is higher priority.

## What it looks like
Not yet recorded; for now, just look at [the official API docs](https://h.readthedocs.io/en/latest/api-reference/v1/#tag/annotations/paths/~1annotations~1{id}~1hide/put).