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

