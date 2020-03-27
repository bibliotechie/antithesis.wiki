Tracking issue: https://github.com/bibliotechie/antithesis/issues/28

## What it does
A `GET` request to `/users/{user}` returns the information for that user. Note that this is not for browsing user profiles, as it's intended to be run by an authority with the requisite authorization, not regular users.

## Do we need it?
There is no obvious reason we would ever need to implement this.

## What it looks like
Not yet recorded; for now, just look at [the official API docs](https://h.readthedocs.io/en/latest/api-reference/v1/#tag/users/paths/~1users/post).