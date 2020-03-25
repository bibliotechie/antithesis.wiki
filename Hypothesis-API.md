The hypothesis API is ostensibly documented here:

https://h.readthedocs.io/en/latest/api-reference/v1/

However, the documentation isn't enough to create our own implementation (e.g., many fields only have names, not descriptions of what purpose they serve). This part of the wiki is intended to document the API for our purposes --- what it is, what it does, how it works, etc.. 

## General rules for our implementation
Because we're presumably going to be a small project merging two larger projects (Amusewiki and Hypothesis), we can't just hack around as though these code bases are our own. We need to manage our design such that upstream commits can easily be merged, and our patch series rebased. Because of this, there will be instances where it would be nice to redesign how the API works to better suit us, but we should avoid doing so because changes in that sort of thing could lead to ugly patches down the road. In other words: it will pay off to keep a clean boundary between the two halves of the project, and the API as it exists is a good way to do that.

We are currently targeting v1 of the API. v2 (experimental) is basically the same as v1 right now, but we should keep an eye on its development so that we don't get blindsided when the upstream client switches over. That said, my expectation is that the Hypothesis devs will leave plenty of transition time. Even though I'm not aware of any alternative clients, they seem to take their role as vanguard of the web annotation standard seriously.

## The API

|Request|           Endpoint         | Link                                                |
|-------|----------------------------|-----------------------------------------------------|
|       | **General**                |                                                     |
|GET    |/                           | [[Hypothesis API: GET root]]                        |
|GET    |/links                      | [[Hypothesis API: GET links]]                       |
|       | **Annotations**            |                                                     |
|POST   |/annotations                | [[Hypothesis API: POST annotations]]                |
|GET    |/search                     | [[Hypothesis API: GET search]]                      |
|GET    |/annotations/{id}           | [[Hypothesis API: GET annotations {id}]]            |
|PATCH  |/annotations/{id}           | [[Hypothesis API: PATCH annotations {id}]]          |
|DEL    |/annotations/{id}           | [[Hypothesis API: DEL annotations {id}]]            |
|PUT    |/annotations/{id}/flag      | [[Hypothesis API: PUT annotations {id} flag]]       |
|PUT    |/annotations/{id}/hide      | [[Hypothesis API: PUT annotations {id} hide]]       |
|DEL    |/annotations/{id}/hide      | [[Hypothesis API: DEL annotations {id} hide]]       |
|       | **Groups**                 |                                                     |
|GET    |/groups                     | [[Hypothesis API: GET groups]]                      |
|POST   |/groups                     | [[Hypothesis API: POST groups]]                     |
|GET    |/groups/{id}                | [[Hypothesis API: GET groups {id}]]                 |
|PATCH  |/groups/{id}                | [[Hypothesis API: PATCH groups {id}]]               |
|PUT    |/groups/{id}                | [[Hypothesis API: PUT groups {id}]]                 |
|GET    |/groups/{id}/members        | [[Hypothesis API: GET groups {id} members]]         |
|POST   |/groups/{id}/members/{user} | [[Hypothesis API: POST groups {id} members {user}]] |
|DEL    |/groups/{id}/members/{user} | [[Hypothesis API: DEL groups {id} members {user}]]  |
|       | **Profile**                |                                                     |
|GET    |/profile                    | [[Hypothesis API: GET profile]]                     |
|GET    |/profile/groups             | [[Hypothesis API: GET profile groups]]              |
|       | **Users**                  |                                                     |
|POST   |/users                      | [[Hypothesis API: POST users]]                      |
|GET    |/users/{user}               | [[Hypothesis API: GET users {user}]]                |
|PATCH  |/users/{username}           | [[Hypothesis API: PATCH users {username}]]          |



