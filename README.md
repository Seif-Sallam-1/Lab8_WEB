# Lab 8 Posts API

A small REST API for creating and managing posts and their comments. It is built with Express and keeps its data in memory.

## Requirements

- Node.js 18 or newer
- npm

## Run the project

From the project directory, install the dependencies and start the server:

```powershell
npm ci
node index.js
```

The API listens at `http://localhost:3000`. Stop it with `Ctrl+C`. Posts and comments are stored in memory, so they reset when the server restarts.

## API

All request and response bodies use JSON. Post and comment IDs are assigned by the server.

| Method | Endpoint | Purpose | Success | Not found |
| --- | --- | --- | --- | --- |
| `POST` | `/posts` | Create a post | `201 Created` | — |
| `GET` | `/posts` | List all posts | `200 OK` | — |
| `GET` | `/posts/:id` | Get a post | `200 OK` | `404 Not Found` |
| `PUT` | `/posts/:id` | Update a post | `200 OK` | `404 Not Found` |
| `DELETE` | `/posts/:id` | Delete a post | `200 OK` | `404 Not Found` |
| `POST` | `/posts/:id/comments` | Add a comment | `201 Created` | `404 Not Found` |
| `GET` | `/posts/:id/comments` | List a post's comments | `200 OK` | `404 Not Found` |

### Posts

Create a post with `title` and `content`:

```json
{
  "title": "A Small Reminder to Take a Break",
  "content": "A short walk and a glass of water can help me refocus."
}
```

A post response includes its ID and comments array:

```json
{
  "id": 1,
  "title": "A Small Reminder to Take a Break",
  "content": "A short walk and a glass of water can help me refocus.",
  "comments": []
}
```

`PUT /posts/:id` accepts either or both of `title` and `content`; fields not included in the request stay unchanged.

### Comments

Add a comment using `author` and `text`:

```json
{
  "author": "Seif Emad",
  "text": "Taking a short break helps me return with a clearer mind."
}
```

The comment response contains `id`, `author`, and `text`. If `author` is omitted, it defaults to `"Anonymous"`. The comment text can be sent as `text` or, for compatibility, as `content`.

### Errors

Requests for a post that does not exist return `404 Not Found`:

```json
{
  "error": "Post not found"
}
```

## Try it with PowerShell

These examples use `curl.exe` and PowerShell's `--%` stop-parsing token so JSON quotes reach curl correctly. Start with the create request, then use the returned post ID in place of `1` in the remaining commands.

```powershell
curl.exe --% -i -X POST http://localhost:3000/posts -H "Content-Type: application/json" -d "{""title"":""A Small Reminder to Take a Break"",""content"":""A short walk and a glass of water can help me refocus.""}"
curl.exe -i http://localhost:3000/posts
curl.exe -i http://localhost:3000/posts/1
curl.exe --% -i -X PUT http://localhost:3000/posts/1 -H "Content-Type: application/json" -d "{""title"":""A Quick Reset for a Better Day""}"
curl.exe --% -i -X POST http://localhost:3000/posts/1/comments -H "Content-Type: application/json" -d "{""author"":""Seif Emad"",""text"":""Taking a short break helps me return with a clearer mind.""}"
curl.exe -i http://localhost:3000/posts/1/comments
curl.exe -i -X DELETE http://localhost:3000/posts/1
```
