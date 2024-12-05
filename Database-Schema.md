# Database Schema
![db](https://github.com/user-attachments/assets/46e3330c-13ec-4ec9-a4e3-064c6f6cf87b)


## Collections and Documents

### Users
- **Documents**: Represent individual users.
- **Fields**:
  - `age`: Number
  - `created_time`: Timestamp
  - `display_name`: String
  - `email`: String
  - `phone_number`: String
  - `photo_url`: String
  - `uid`: String (Primary Key)

### Items
- **Documents**: Represent items associated with users.
- **Fields**:
  - `className`: String
  - `created_at`: Timestamp
  - `description`: String
  - `image`: String
  - `locationType`: String
  - `price`: Number
  - `professor`: String
  - `title`: String
  - `type`: String
  - `user`: Reference (Links to `Users` collection)

### Survey
- **Documents**: Represent user-submitted surveys.
- **Fields**:
  - `rating`: Number
  - `recommend`: Number
  - `timestamp`: Timestamp
  - `user`: Reference (Links to `Users` collection)

### Chats
- **Documents**: Represent chat interactions between users.
- **Fields**:
  - `lastMessage`: String
  - `timeStamp`: Timestamp
  - `userIds`: Array of References (Links to `Users` collection)
  - `userNames`: Array of Strings



```json
{
  "collections": {
    "users": {
      "description": "Collection of user documents.",
      "fields": {
        "age": { "type": "number", "description": "Age of the user" },
        "created_time": { "type": "timestamp", "description": "Account creation timestamp" },
        "display_name": { "type": "string", "description": "User's display name" },
        "email": { "type": "string", "description": "User's email address" },
        "phone_number": { "type": "string", "description": "User's phone number" },
        "photo_url": { "type": "string", "description": "URL to the user's profile photo" },
        "uid": { "type": "string", "primaryKey": true, "description": "Unique identifier for the user" }
      }
    },
    "items": {
      "description": "Collection of item documents.",
      "fields": {
        "className": { "type": "string", "description": "Class name associated with the item" },
        "created_at": { "type": "timestamp", "description": "Timestamp when the item was created" },
        "description": { "type": "string", "description": "Description of the item" },
        "image": { "type": "string", "description": "URL to the item's image" },
        "locationType": { "type": "string", "description": "Location type of the item (e.g., Physical)" },
        "price": { "type": "number", "description": "Price of the item" },
        "professor": { "type": "string", "description": "Professor associated with the item" },
        "title": { "type": "string", "description": "Title of the item" },
        "type": { "type": "string", "description": "Type of the item (e.g., Textbook)" },
        "user": { "type": "reference", "ref": "users", "description": "Reference to the user who created the item" }
      }
    },
    "survey": {
      "description": "Collection of survey documents.",
      "fields": {
        "rating": { "type": "number", "description": "Rating provided in the survey" },
        "recommend": { "type": "number", "description": "Recommendation score in the survey" },
        "timestamp": { "type": "timestamp", "description": "Timestamp of the survey submission" },
        "user": { "type": "reference", "ref": "users", "description": "Reference to the user who submitted the survey" }
      }
    },
    "chats": {
      "description": "Collection of chat documents.",
      "fields": {
        "lastMessage": { "type": "string", "description": "Last message sent in the chat" },
        "timeStamp": { "type": "timestamp", "description": "Timestamp of the last message" },
        "userIds": { "type": "array", "items": { "type": "reference", "ref": "users" }, "description": "Array of user references participating in the chat" },
        "userNames": { "type": "array", "items": { "type": "string" }, "description": "Array of usernames participating in the chat" }
      }
    }
  }
}


```

