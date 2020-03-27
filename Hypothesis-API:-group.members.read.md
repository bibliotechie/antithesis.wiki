Tracking issue: https://github.com/bibliotechie/antithesis/issues/21

## What it does
A `GET` request to `/groups/{id}/members` returns a list of all members of the requested group. Note the difference between the name and the endpoint.

## Do we need it?
There is no reason to implement this until/unless we implement groups as a feature. Even then, it is not currently instantiated in the client. And even _then_, this information could be considered sensitive.

## What it looks like
Not yet recorded; for now, just look at [the official API docs](https://h.readthedocs.io/en/latest/api-reference/v1/#tag/groups/paths/~1groups~1{id}~1members/get).