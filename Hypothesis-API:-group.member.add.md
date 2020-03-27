Tracking issue: https://github.com/bibliotechie/antithesis/issues/22

## What it does
A `POST` request to `/groups/{id}/members/{user}` adds a user to the group. Note the difference between the name and the endpoint.

## Do we need it?
There is no reason to implement this until/unless we implement groups as a feature. Even then, it is not currently instantiated in the client.

## What it looks like
Not yet recorded; for now, just look at [the official API docs](https://h.readthedocs.io/en/latest/api-reference/v1/#tag/groups/paths/~1groups~1{id}~1members~1{user}/post).