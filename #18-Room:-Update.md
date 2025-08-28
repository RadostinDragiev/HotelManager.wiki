## Validation Rules

- **roomNumber** → must be a positive integer, unique, and less than `Integer.MAX_VALUE`  
- **capacity** → must be a positive integer, less than 10  
- **pricePerNight** → must be a positive decimal number  
- **description** → maximum length of 3000 characters  
- **bedTypes** → must contain at least one valid enum value  
- **roomType** → must be a valid enum value  
- **roomStatus** → must be a valid enum value  

---

## Endpoints

### **PUT** /api/rooms/{uuid}
Update an existing room by its UUID.

#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |

#### Path parameters:

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| uuid | UUID  | Yes      | ID of the room to update |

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

## 200 OK

The room was successfully updated.  

#### Body:
No response body returned.

## Possible Errors

| Status Code | Status Message | Message |
| ------------- | ------------- | ------------- |
| 400 | BAD_REQUEST | Validation error |
| 404 | NOT_FOUND | Room with given UUID not found |
| 409 | CONFLICT | Room number already exists |

---

## Test Cases

| #  | Test Case Description | Input Example | Expected Response |
|----|-----------------------|---------------|------------------|
| 1  | Update a valid room | `{ "roomNumber": 101, "roomType": "SINGLE", "capacity": 2, "bedTypes": ["DOUBLE"], "pricePerNight": 120.00, "description": "Updated room", "roomStatus": "AVAILABLE" }` | **200 OK**, empty body |
| 2  | Negative roomNumber | `{ "roomNumber": -5, ... }` | **400 Bad Request**, message `"roomNumber must be positive"` |
| 3  | Room number too large | `{ "roomNumber": 2147483648, ... }` | **400 Bad Request** |
| 4  | Capacity = 0 | `{ "capacity": 0, ... }` | **400 Bad Request**, message `"capacity must be greater than 0"` |
| 5  | Capacity ≥ 10 | `{ "capacity": 10, ... }` | **400 Bad Request**, message `"capacity must be less than 10"` |
| 6  | Negative pricePerNight | `{ "pricePerNight": -50.00, ... }` | **400 Bad Request**, message `"pricePerNight must be positive"` |
| 7  | Description too long (>3000 chars) | `{ "description": "<string length 3001>", ... }` | **400 Bad Request**, message `"description must be at most 3000 characters"` |
| 8  | Duplicate roomNumber | `{ "roomNumber": 101, ... }` | **409 Conflict**, message `"A room with the same room number already exists"` |
| 9  | Room not found | `{ ... }` | **404 Not Found**, message `"Room with given UUID not found"` |
