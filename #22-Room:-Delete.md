## Endpoints

### **DELETE** /api/rooms/{uuid}
Delete room by its UUID.

#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |

#### Path parameters:

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| uuid | UUID  | Yes     | ID of the room |

#### Body parameters
No request body send.

## 200 OK
No response body returned.

## Possible Errors

| Status Code | Status Message | Message |
| ------------- | ------------- | ------------- |
| 404 | NOT_FOUND | Room with given UUID not found |
