<p align="center">
  <a href="https://scrapfly.io/scrapers/reddit"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Reddit Scraper for Python. Communities, posts and comments." width="100%">
  </picture></a>
</p>

# Reddit Scraper for Python

Use `scrape_subreddit` to list posts in a community. To read a particular discussion, pass its URL to `scrape_post`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-reddit-social-data) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/reddit-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [reddit.py](reddit.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_post` | `url`, `sort` | None |
| `scrape_subreddit` | `subreddit_id` | `max_pages` |
| `scrape_user_comments` | `username`, `sort` | `max_pages` |
| `scrape_user_posts` | `username`, `sort` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_subreddit '{"subreddit_id": "SUBREDDIT_ID", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_subreddit`

```json
{
  "type": "object",
  "properties": {
    "info": {
      "type": "object",
      "properties": {
        "id": {"type": "string"},
        "description": {"type": ["string", "null"]},
        "members": {"type": "integer"},
        "rank": {"type": ["string", "null"]},
        "bookmarks": {
          "type": "object",
          "properties": {
            "Wiki": {"type": "string"},
            "YouTube": {"type": "string"},
            "Discord": {"type": "string"},
            "Twitch": {"type": "string"}
          }
        },
        "url": {"type": "string"}
      }
    },
    "posts": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "authorProfile": {"type": "string"},
          "authorId": {"type": ["string", "null"]},
          "title": {"type": ["string", "null"]},
          "link": {"type": "string"},
          "publishingDate": {"type": ["string", "null"]},
          "postId": {"type": ["string", "null"]},
          "postLabel": {"type": ["string", "null"]},
          "postUpvotes": {"type": "integer"},
          "commentCount": {"type": "integer"},
          "attachmentType": {"type": "string"},
          "attachmentLink": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_post</code> · info, comments</summary>

```json
{
  "type": "object",
  "properties": {
    "info": {
      "type": "object",
      "properties": {
        "authorId": {"type": ["string", "null"]},
        "author": {"type": "string"},
        "authorProfile": {"type": "string"},
        "subreddit": {"type": ["string", "null"]},
        "postId": {"type": ["string", "null"]},
        "postLabel": {"type": ["string", "null"]},
        "publishingDate": {"type": ["string", "null"]},
        "postTitle": {"type": ["string", "null"]},
        "postLink": {"type": ["string", "null"]},
        "commentCount": {"type": "integer"},
        "upvoteCount": {"type": "integer"},
        "attachmentType": {"type": ["string", "null"]},
        "attachmentLink": {"type": ["string", "null"]}
      }
    },
    "comments": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "authorId": {"type": ["string", "null"]},
          "author": {"type": ["string", "null"]},
          "authorProfile": {"type": ["string", "null"]},
          "commentId": {"type": "string"},
          "link": {"type": ["string", "null"]},
          "publishingDate": {"type": ["string", "null"]},
          "commentBody": {"type": ["string", "null"]},
          "upvotes": {"type": ["integer", "null"]}
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_user_comments</code> · authorId, author, authorProfile, commentId</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "authorId": {"type": ["string", "null"]},
      "author": {"type": "string"},
      "authorProfile": {"type": "string"},
      "commentId": {"type": ["string", "null"]},
      "commentLink": {"type": "string"},
      "commentBody": {"type": ["string", "null"]},
      "attachedCommentLinks": {"type": "array", "items": {"type": "string"}},
      "publishingDate": {"type": ["string", "null"]},
      "upvotes": {"type": ["integer", "null"]},
      "replyTo": {
        "type": "object",
        "properties": {
          "postTitle": {"type": ["string", "null"]},
          "postLink": {"type": ["string", "null"]},
          "postAuthor": {"type": ["string", "null"]},
          "postSubreddit": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_user_posts</code> · authorId, author, authorProfile, postId</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "authorId": {"type": ["string", "null"]},
      "author": {"type": "string"},
      "authorProfile": {"type": "string"},
      "postId": {"type": ["string", "null"]},
      "postLink": {"type": "string"},
      "postTitle": {"type": ["string", "null"]},
      "postSubreddit": {"type": ["string", "null"]},
      "publishingDate": {"type": ["string", "null"]},
      "commentCount": {"type": "integer"},
      "postScore": {"type": "integer"},
      "attachmentType": {"type": "string"},
      "attachmentLink": {"type": ["string", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/reddit-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
