## Room Entity

| Field         | Type            | Constraints | Description |
| ------------- | --------------- | ------------|-------------|
| uuid          | UUID            | Generated   | Unique identifier for the room |
| roomNumber    | integer         | Positive, Unique, < Integer.MAX_VALUE | Human-readable room number |
| roomType      | RoomType (enum) | Required    | Allowed values: ["SINGLE", "DOUBLE", "SUITE"] |
| capacity      | integer         | Positive, < 10 | Maximum number of guests |
| bedType       | BedType (enum)  | Required    | Allowed values: ["SINGLE", "DOUBLE", "QUEEN", "KING"] |
| pricePerNight | BigDecimal      | Positive    | Nightly rate |
| description   | string          | ≤ 3000 chars | Optional description of the room |
| status        | RoomStatus (enum) | Required  | Allowed values: ["AVAILABLE", "OCCUPIED", "MAINTENANCE"] |
| createdAt     | LocalDateTime   | Auto-set on creation | Timestamp when the room was created |
| createdBy     | User            | TODO: Spring Security | User who created the room |
| updatedAt     | LocalDateTime   | Auto-set on update   | Timestamp when the room was last updated |
| updatedBy     | User            | TODO: Spring Security | User who last updated the room |

---

## Validation Rules

- **roomNumber** → must be a positive integer, unique, and less than `Integer.MAX_VALUE`  
- **capacity** → must be a positive integer, less than 10  
- **pricePerNight** → must be a positive decimal number  
- **description** → maximum length of 3000 characters  

---

## Endpoints
**POST** /api/rooms
#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Body parameters
```json
{
  "roomNumber": "string",
  "roomType": "string",
  "capacity": "integer",
  "bedTypes": ["string"],
  "pricePerNight": "number",
  "description": "string",
  "roomStatus": "string"
}
```

#### 201 Created
The room was successfully created.  

#### Headers:
| Name | Example | Description |
| ------------- | ------------- | ------------- |
| Location | /api/rooms/123 | URL of the newly created room resource |

#### Body:
No response body returned.

#### Possible Errors:

| Status Code | Status Message | Message |
| ------------- | ------------- | ------------- |
| 400 | BAD_REQUEST | Validation error |

---

## Test Cases

| #  | Test Case Description | Input Example | Expected Response |
|----|-----------------------|---------------|------------------|
| 1  | Create a valid room | `{ "roomNumber": 101, "roomType": "SINGLE", "capacity": 2, "bedType": "DOUBLE", "pricePerNight": 120.00, "description": "Nice room", "roomStatus": "AVAILABLE" }` | **201 Created**, `Location` header present, empty body |
| 3  | Negative roomNumber | `{ "roomNumber": -5, ... }` | **400 Bad Request**, message `"roomNumber must be positive"` |
| 4  | Room number too large | `{ "roomNumber": 2147483648, ... }` | **400 Bad Request** |
| 5  | Capacity = 0 | `{ "capacity": 0, ... }` | **400 Bad Request**, message `"capacity must be greater than 0"` |
| 6  | Capacity ≥ 10 | `{ "capacity": 10, ... }` | **400 Bad Request**, message `"capacity must be less than 10"` |
| 7  | Negative pricePerNight | `{ "pricePerNight": -50.00, ... }` | **400 Bad Request**, message `"pricePerNight must be positive"` |
| 8  | Description too long (>3000 chars) | `{ "description": "<string length 3001>", ... }` | **400 Bad Request**, message `"description must be at most 3000 characters"` |
