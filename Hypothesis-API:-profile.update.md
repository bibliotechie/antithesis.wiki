Tracking issue: https://github.com/bibliotechie/antithesis/issues/26

## What it does
A `PATCH` request to `/profile` modifies profile information for the user who made the request. Note that this endpoint is not documented upstream, but is listed in [[the index|Hypothesis API: GET root]].

## Do we need it?
Likely not necessary for MVP. The client does instantiate it, and while it's not yet clear where it's used, there's a good chance we'll want to implement it at some point.

## What it looks like
Unknown.