# API Documentation


## Purpose
This document describes the cloud function searchItems, which is triggered on the search page to filter and search through items stored in the Firestore database. The function returns items with additional user data formatted for display.

## API Endpoints
Endpoint: searchItems
URL: /searchItems
Method: POST
Purpose: Fetch and filter items from the Firestore items collection, including associated user information.
Request and Response Formats
Request Format
Headers: No authentication or custom headers required.
Body: None (the function does not require any input data from the request body).



## Success (HTTP 200)
Returns a JSON array of items. Each item includes:

id: Unique identifier for the item (document ID).
className: The class name associated with the item.
created_at: ISO-formatted timestamp of when the item was created.
description: Description of the item.
image: URL of the item's image.
locationType: Location type of the item (e.g., Physical).
price: Price of the item.
professor: Name of the professor associated with the item.
title: Title of the item.
type: Type of the item (e.g., Textbook).
user: Display name of the user associated with the item or "Unknown" if unavailable.
userID: The Firestore document ID of the user associated with the item.
Example Response:

```json
[
  {
    "id": "abc123",
    "className": "ENG104",
    "created_at": "2024-11-18T08:35:59.000Z",
    "description": "English class",
    "image": "https://example.com/image.png",
    "locationType": "Physical",
    "price": 20,
    "professor": "Jim",
    "title": "Book",
    "type": "Textbook",
    "user": "bobby",
    "userID": "Rr9dxbb4TkeIrEqb4v9bMByr54s1"
  }
]
```


### Error (HTTP 500)
Returns a JSON object with an error message if the function fails.

Example Error Response:

```json
{
  "error": "Internal Server Error"
}
```

## Authentication
This cloud function does not use authentication mechanisms. It is accessible publicly without API keys or tokens. Consider implementing authentication if sensitive data is added in the future.