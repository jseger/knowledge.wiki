## Use nouns for endpoints
An example API for Books
- GET /books retrieves an list of books
- POST /books creates a book
- PUT/PATCH /books/:id updates a book
- DELETE /books/:id deletes a book

## JSON is standard

```
Content-Type = application/json
```

## HTTP Status codes
- 200 for success
- 201 for creation
- 400 for bad requests
- 401 for unauthorized requests
- 403 for missing permissions
- 404 for not found
- 429 for too many requests
- 5xx for internal errors

## Standard Messages

### Errors
```json
{
  "code": "book/not_found",
  "message": "A book with ID 6 could not be round"
}
```

### Arrays
```json
{
  "items": [
    {
      "title": "Something for Dummies"
    },
    {
      "title": "Sherlock Holmes"
    }
  ],
  "page": 1,
  "pageSize": 2,
  "total": 3445656312
}
```

## Extended responses

```
GET /books/:id
{
  "id": 6,
  "title": "Something for dummies"
}

GET /books/:id?extended=true
{
  "id": 6,
  "title": "Something for Dummies",
  "author": {
    "id": 899,
    "name": "Bo Jackson"
  }
}
```

## CORS

- Access-Control-Allow-Methods
- Access-Control-Allow-Headers
- Access-Control-Allow-Origin

## UTC Dates
```json
{
  "dueDate": "2022-10-04:T12:34:02Z"
}
```

## Health Checkpoint
```
GET /health
{
  "code": "health/good,
  "message": "Everything is fine"
}
```