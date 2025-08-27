Room entity:
- UUID uuid;
- int roomNumber;
- RoomType roomType; -> RoomType
- int capacity;
- BedType bedType; -> BedType
- BigDecimal pricePerNight;
- String description;
- RoomStatus status; -> RoomStatus
- LocalDateTime createdAt; -> On creation of the room
- User createdBy; -> TODO: This part should be implemented in Spring Security story
- LocalDateTime updatedAt; -> On update of the room
- User updatedBy; -> TODO: This part should be implemented in Spring Security story

Validation:
- roomNumber -> Should be positive number, unique, less than Integer.MAX_VALUE
- capacity -> Should be positive number, less than 10
- pricePerNight -> Should be positive number
- description -> Should be max of 3000 characters

Test cases: