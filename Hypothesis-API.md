The hypothesis API is ostensibly documented here:

https://h.readthedocs.io/en/latest/api-reference/v1/

However, the documentation isn't enough to create our own implementation (e.g., many fields only have names, not descriptions of what purpose they serve). This part of the wiki is intended to document the API for our purposes --- what it is, what it does, how it works, etc.. 

## General rules for our implementation
Because we're presumably going to be a small project merging two larger projects (Amusewiki and Hypothesis), we can't just hack around as though these code bases are our own. We need to manage our design such that upstream commits can easily be merged, and our patch series rebased. Because of this, there will be instances where it would be nice to redesign how the API works to better suit us, but we should avoid doing so because changes in that sort of thing could lead to ugly patches down the road. In other words: it will pay off to keep a clean boundary between the two halves of the project, and the API as it exists is a good way to do that.

We are currently targeting v1 of the API. [v2 (experimental)](https://h.readthedocs.io/en/latest/api-reference/v2/) is basically the same as v1 right now, but we should [keep an eye on its development](https://github.com/hypothesis/h/commits/master/docs/_extra/api-reference/hypothesis-v2.yaml) so that we don't get blindsided when the upstream client switches over. That said, my expectation is that the Hypothesis devs will leave plenty of transition time. Even though I'm not aware of any alternative clients, they seem to take their role as vanguard of the web annotation standard seriously.

For now, we are only targeting portions of the API that are actually used by [the client](https://github.com/bibliotechie/client). This includes the MVP, as well as any foreseeable future release. You can find the code where these API calls are created in the client [towards the end of the `api.js` file](https://github.com/bibliotechie/client/blob/master/src/sidebar/services/api.js). We do, however, still document every portion of the API known to us, in case it proves useful for reasons other than creating our own implementation of it. Which portions we're planning on implementing, and when, should be primarily tracked through [the issue tracker](https://github.com/bibliotechie/antithesis/issues).

## The API

|Request|           Endpoint         | Link                                       |
|-------|----------------------------|--------------------------------------------|
|       | **General**                |                                            |
|GET    |/                           | [[Hypothesis API: index]]                  |
|GET    |/links                      | [[Hypothesis API: links]]                  |
|POST   |/bulk                       | [[Hypothesis API: bulk]]                   |
|       | **Annotations**            |                                            |
|GET    |/search                     | [[Hypothesis API: search]]                 |
|POST   |/annotations                | [[Hypothesis API: annotation.create]]      |
|GET    |/annotations/{id}           | [[Hypothesis API: annotation.read]]        |
|PATCH  |/annotations/{id}           | [[Hypothesis API: annotation.update]]      |
|DEL    |/annotations/{id}           | [[Hypothesis API: annotation.delete]]      |
|PUT    |/annotations/{id}/flag      | [[Hypothesis API: annotation.flag]]        |
|PUT    |/annotations/{id}/hide      | [[Hypothesis API: annotation.hide]]        |
|DEL    |/annotations/{id}/hide      | [[Hypothesis API: annotation.unhide]]      |
|       | **Groups**                 |                                            |
|GET    |/groups                     | [[Hypothesis API: groups.read]]            |
|POST   |/groups                     | [[Hypothesis API: group.create]]           |
|GET    |/groups/{id}                | [[Hypothesis API: group.read]]             |
|PATCH  |/groups/{id}                | [[Hypothesis API: group.update]]           |
|PUT    |/groups/{id}                | [[Hypothesis API: group.create_or_update]] |
|GET    |/groups/{id}/members        | [[Hypothesis API: group.members.read]]     |
|POST   |/groups/{id}/members/{user} | [[Hypothesis API: group.member.add]]       |
|DEL    |/groups/{id}/members/{user} | [[Hypothesis API: group.member.delete]]    |
|       | **Profile**                |                                            |
|GET    |/profile                    | [[Hypothesis API: profile.read]]           |
|GET    |/profile/groups             | [[Hypothesis API: profile.groups.read]]    |
|PATCG  |/profile                    | [[Hypothesis API: profile.update]]         |
|       | **Users**                  |                                            |
|POST   |/users                      | [[Hypothesis API: user.create]]            |
|GET    |/users/{user}               | [[Hypothesis API: user.read]]              |
|PATCH  |/users/{username}           | [[Hypothesis API: user.update]]            |



