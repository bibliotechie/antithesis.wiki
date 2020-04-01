Tracking issue: https://github.com/bibliotechie/antithesis/issues/7

## What it does
A `GET` request to `/` --- i.e., the root (e.g., `http://example.com/api/`) --- returns a JSON representation of the available API endpoints.

## Do we need it?
Yes. Highest priority for MVP, and will require updating as we implement more endpoints. The client uses this endpoint to map the names of endpoints to their locations. I.e., if we implement a part of the API but don't add it here with the correct name and URL, the client will not be able to use it.

## What it looks like
The response is a JSON representation of a single object, `"links"`, that maps to a collection of objects, each representing a "class" of API endpoints (I don't know the correct terminology), or a single API endpoint. Each "class" also contains some number of API endpoints, and potentially sub-classes. Each API endpoint is represented as an object with three fields: `"method"`, which gives the endpoint HTTP method; `"url"`, which gives the location of that endpoint as a URL; and `"desc"`, which gives a very short description of what that endpoint does. See the recorded response below for an example. E.g., the first endpoint represented there is [[annotation.create|Hypothesis API: annotation.create]]. Note that the names of endpoints **do not** necessarily correspond to the location of the endpoint.

The client appears to aggressively cache the response, and it takes no parameters, so it presumably is intended to be completely static.

Params: None

Response:
```
{
  "JSON": {
    "links": {
      "annotation": {
        "create": {
          "method": "POST",
          "url": "https://hypothes.is/api/annotations",
          "desc": "Create an annotation"
        },
        "delete": {
          "method": "DELETE",
          "url": "https://hypothes.is/api/annotations/:id",
          "desc": "Delete an annotation"
        },
        "read": {
          "method": "GET",
          "url": "https://hypothes.is/api/annotations/:id",
          "desc": "Fetch an annotation"
        },
        "update": {
          "method": "PATCH",
          "url": "https://hypothes.is/api/annotations/:id",
          "desc": "Update an annotation"
        },
        "flag": {
          "method": "PUT",
          "url": "https://hypothes.is/api/annotations/:id/flag",
          "desc": "Flag an annotation for review"
        },
        "hide": {
          "method": "PUT",
          "url": "https://hypothes.is/api/annotations/:id/hide",
          "desc": "Hide an annotation as a group moderator"
        },
        "unhide": {
          "method": "DELETE",
          "url": "https://hypothes.is/api/annotations/:id/hide",
          "desc": "Unhide an annotation as a group moderator"
        }
      },
      "search": {
        "method": "GET",
        "url": "https://hypothes.is/api/search",
        "desc": "Search for annotations"
      },
      "bulk": {
        "method": "POST",
        "url": "https://hypothes.is/api/bulk",
        "desc": "Perform multiple operations in one call"
      },
      "group": {
        "member": {
          "add": {
            "method": "POST",
            "url": "https://hypothes.is/api/groups/:pubid/members/:userid",
            "desc": "Add the user in the request params to a group."
          },
          "delete": {
            "method": "DELETE",
            "url": "https://hypothes.is/api/groups/:pubid/members/:userid",
            "desc": "Remove the current user from a group"
          }
        },
        "create": {
          "method": "POST",
          "url": "https://hypothes.is/api/groups",
          "desc": "Create a new group"
        },
        "read": {
          "method": "GET",
          "url": "https://hypothes.is/api/groups/:id",
          "desc": "Fetch a group"
        },
        "members": {
          "read": {
            "method": "GET",
            "url": "https://hypothes.is/api/groups/:pubid/members",
            "desc": "Fetch all members of a group"
          }
        },
        "update": {
          "method": "PATCH",
          "url": "https://hypothes.is/api/groups/:id",
          "desc": "Update a group"
        },
        "create_or_update": {
          "method": "PUT",
          "url": "https://hypothes.is/api/groups/:id",
          "desc": "Create or update a group"
        }
      },
      "groups": {
        "read": {
          "method": "GET",
          "url": "https://hypothes.is/api/groups",
          "desc": "Fetch the user's groups"
        }
      },
      "links": {
        "method": "GET",
        "url": "https://hypothes.is/api/links",
        "desc": "URL templates for generating URLs for HTML pages"
      },
      "profile": {
        "read": {
          "method": "GET",
          "url": "https://hypothes.is/api/profile",
          "desc": "Fetch the user's profile"
        },
        "groups": {
          "read": {
            "method": "GET",
            "url": "https://hypothes.is/api/profile/groups",
            "desc": "Fetch the current user's groups"
          }
        },
        "update": {
          "method": "PATCH",
          "url": "https://hypothes.is/api/profile",
          "desc": "Update a user's preferences"
        }
      },
      "user": {
        "create": {
          "method": "POST",
          "url": "https://hypothes.is/api/users",
          "desc": "Create a new user"
        },
        "read": {
          "method": "GET",
          "url": "https://hypothes.is/api/users/:userid",
          "desc": "Fetch a user"
        },
        "update": {
          "method": "PATCH",
          "url": "https://hypothes.is/api/users/:username",
          "desc": "Update a user"
        }
      }
    }
  }
}
```