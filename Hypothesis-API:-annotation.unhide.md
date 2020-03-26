Tracking issue: TBD

## What it does
A `DELETE` request to `/annotations/{id}/hide` (from an authenticated group moderator for the group the given annotation is a part of) removes the hide property from that annotation, making it visible again.

## Do we need it?
Priority is strictly less than [[Hypothesis API: PUT annotations {id} hide]].

## What it looks like
Not yet recorded; for now, just look at [the official API docs](https://h.readthedocs.io/en/latest/api-reference/v1/#tag/annotations/paths/~1annotations~1{id}~1hide/delete).