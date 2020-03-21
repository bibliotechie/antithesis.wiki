Tracking issue: https://github.com/bibliotechie/antithesis/issues/9

## What it does
A `GET` request to `/search` returns some number of annotations matching a query. This appears to be the primary way of actually retrieving annotations.

## Do we need it?
We likely don't need everything, at least not for an MVP, but at the very least, "get all annotations on this page" is a must-have.

## What it looks like
Observed params (logged out):
```
{
  "Query String": {
    "_separate_replies": "true",
    "group": "__world__",
    "limit": "200",
    "offset": "0",
    "order": "asc",
    "sort": "created",
    "uri": "https://web.hypothes.is/blog/8-million-hypothesis-annotations/"
  }
}
```

Observed response (logged out, and only a single annotation; we'll need more examples later):
```
{
  "JSON": {
    "total": 1,
    "rows": [
      {
        "id": "CXyo_iZcEeq6jFuVtMlZPg",
        "created": "2019-12-24T14:45:32.515365+00:00",
        "updated": "2020-02-02T15:13:27.066722+00:00",
        "user": "acct:heatherstaines@hypothes.is",
        "uri": "https://web.hypothes.is/blog/8-million-hypothesis-annotations/",
        "text": "I remember when we passed 1 million annotations back in early February 2017. I couldn't be more thrilled to see the continuing acceleration in the numbers. I can't wait until the web browsers include annotation by default to make it even easier to use open annotation. Let's make that happen! Return to [try another 100K adventure](https://web.hypothes.is/blog/100000-annotations/)!",
        "tags": [
          "annotation",
          "milestones"
        ],
        "group": "__world__",
        "permissions": {
          "read": [
            "group:__world__"
          ],
          "admin": [
            "acct:heatherstaines@hypothes.is"
          ],
          "update": [
            "acct:heatherstaines@hypothes.is"
          ],
          "delete": [
            "acct:heatherstaines@hypothes.is"
          ]
        },
        "target": [
          {
            "source": "https://web.hypothes.is/blog/8-million-hypothesis-annotations/",
            "selector": [
              {
                "type": "RangeSelector",
                "endOffset": 329,
                "startOffset": 71,
                "endContainer": "/div[2]/main[1]/div[1]/section[1]/article[1]/div[2]/div[1]/div[1]/div[1]/div[1]/div[1]/p[2]",
                "startContainer": "/div[2]/main[1]/div[1]/section[1]/article[1]/div[2]/div[1]/div[1]/div[1]/div[1]/div[1]/p[2]"
              },
              {
                "end": 1502,
                "type": "TextPositionSelector",
                "start": 1244
              },
              {
                "type": "TextQuoteSelector",
                "exact": "Over 300,000 people have created Hypothesis accounts — including over 100,000 just this year — and are actively annotating more than ever: we’ve seen over 10,000 active users every month this fall, with over 15,000 active users in both September and October.",
                "prefix": "eated by more people than ever. ",
                "suffix": "\n\nHypothesis in education\nAs we "
              }
            ]
          }
        ],
        "document": {
          "title": [
            "8 Million Hypothesis Annotations"
          ]
        },
        "links": {
          "html": "https://hypothes.is/a/CXyo_iZcEeq6jFuVtMlZPg",
          "incontext": "https://hyp.is/CXyo_iZcEeq6jFuVtMlZPg/web.hypothes.is/blog/8-million-hypothesis-annotations/",
          "json": "https://hypothes.is/api/annotations/CXyo_iZcEeq6jFuVtMlZPg"
        },
        "flagged": false,
        "hidden": false,
        "user_info": {
          "display_name": "Heather Staines"
        }
      }
    ],
    "replies": []
  },
  "Response Payload": {
    "EDITOR_CONFIG": {
      "text": "{\"total\": 1, \"rows\": [{\"id\": \"CXyo_iZcEeq6jFuVtMlZPg\", \"created\": \"2019-12-24T14:45:32.515365+00:00\", \"updated\": \"2020-02-02T15:13:27.066722+00:00\", \"user\": \"acct:heatherstaines@hypothes.is\", \"uri\": \"https://web.hypothes.is/blog/8-million-hypothesis-annotations/\", \"text\": \"I remember when we passed 1 million annotations back in early February 2017. I couldn't be more thrilled to see the continuing acceleration in the numbers. I can't wait until the web browsers include annotation by default to make it even easier to use open annotation. Let's make that happen! Return to [try another 100K adventure](https://web.hypothes.is/blog/100000-annotations/)!\", \"tags\": [\"annotation\", \"milestones\"], \"group\": \"__world__\", \"permissions\": {\"read\": [\"group:__world__\"], \"admin\": [\"acct:heatherstaines@hypothes.is\"], \"update\": [\"acct:heatherstaines@hypothes.is\"], \"delete\": [\"acct:heatherstaines@hypothes.is\"]}, \"target\": [{\"source\": \"https://web.hypothes.is/blog/8-million-hypothesis-annotations/\", \"selector\": [{\"type\": \"RangeSelector\", \"endOffset\": 329, \"startOffset\": 71, \"endContainer\": \"/div[2]/main[1]/div[1]/section[1]/article[1]/div[2]/div[1]/div[1]/div[1]/div[1]/div[1]/p[2]\", \"startContainer\": \"/div[2]/main[1]/div[1]/section[1]/article[1]/div[2]/div[1]/div[1]/div[1]/div[1]/div[1]/p[2]\"}, {\"end\": 1502, \"type\": \"TextPositionSelector\", \"start\": 1244}, {\"type\": \"TextQuoteSelector\", \"exact\": \"Over 300,000 people have created Hypothesis accounts \\u2014 including over 100,000 just this year \\u2014 and are actively annotating more than ever: we\\u2019ve seen over 10,000 active users every month this fall, with over 15,000 active users in both September and October.\", \"prefix\": \"eated by more people than ever. \", \"suffix\": \"\n\nHypothesis in education\nAs we \"}]}], \"document\": {\"title\": [\"8 Million Hypothesis Annotations\"]}, \"links\": {\"html\": \"https://hypothes.is/a/CXyo_iZcEeq6jFuVtMlZPg\", \"incontext\": \"https://hyp.is/CXyo_iZcEeq6jFuVtMlZPg/web.hypothes.is/blog/8-million-hypothesis-annotations/\", \"json\": \"https://hypothes.is/api/annotations/CXyo_iZcEeq6jFuVtMlZPg\"}, \"flagged\": false, \"hidden\": false, \"user_info\": {\"display_name\": \"Heather Staines\"}}], \"replies\": []}",
      "mode": "application/json"
    }
  }
}
```