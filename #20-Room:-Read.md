## Endpoints

### **GET** /api/rooms/{uuid}
Get room by its UUID.

#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |

#### Path parameters:

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| uuid | UUID  | Yes      | ID of the room |

#### Body parameters
No request body send.

## 200 OK
```json
{
  "id": "string",
  "roomNumber": "string",
  "roomType": "string",
  "capacity": "integer",
  "bedTypes": ["string"],
  "pricePerNight": "number",
  "description": "string",
  "roomStatus": "string"
}
```

## Possible Errors

| Status Code | Status Message | Message |
| ------------- | ------------- | ------------- |
| 400 | BAD_REQUEST | Validation error |
| 404 | NOT_FOUND | Room with given UUID not found |

---

### **GET** /api/rooms
Get all rooms with optional filtering, paging, or sorting.

#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |

#### Query parameters (optional)::

| Name | Type | Description |
| ---- | ---- | ----------- |
| roomType | string  | Filter rooms by type (e.g., "SINGLE") |
| status | string  | Filter rooms by status (e.g., "AVAILABLE") |
| page | integer  | Page number for pagination (default 0) |
| size | integer  | Number of items per page (default 10) |
| sort | string  | Sorting criteria (e.g., "roomNumber,asc") |

#### Body parameters
No request body send.

## 200 OK
```json
{
  "content": [
    {
      "uuid": "string",
      "roomNumber": "string",
      "roomType": "string",
      "capacity": "integer",
      "bedTypes": ["string"],
      "pricePerNight": "number",
      "description": "string",
      "roomStatus": "string",
      "createdAt": "string",
      "createdBy": "string",
      "updatedAt": "string",
      "updatedBy": "string"
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 10,
    "offset": 0,
    "paged": true,
    "unpaged": false
  },
  "totalElements": 1,
  "totalPages": 1,
  "last": true,
  "first": true,
  "sort": {
    "sorted": true,
    "unsorted": false,
    "empty": false
  },
  "numberOfElements": 1,
  "size": 10,
  "number": 0,
  "empty": false
}
```

## Possible Errors

| Status Code | Status Message | Message |
| ------------- | ------------- | ------------- |
| 400 | BAD_REQUEST | Validation error |