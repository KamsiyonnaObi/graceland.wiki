
---

## Endpoints Overview

| Endpoint             | Request Type | Purpose                          |
|----------------------|--------|----------------------------------|
| `/orders`            | GET    | Get all orders                  |
| `/orders/:id`        | GET    | Get an order by ID              |
| `/orders/delete/:id`        | POST | Delete an order by ID           |
| `/orders/search`     | POST    | Search for orders               |
| `/orders/status`     | POST  | Update order status             |
| `/orders/sorted`     | GET    | Get sorted orders               |

---

### 1. **Get All Orders**

**Endpoint:** `GET /orders`

**Description:** Fetches all orders from the database.

**Response:**
- `200`: Returns an array of orders.
- `404`: No orders found.


**Example Request:**

GET /orders/

**Example Response:**
```json
{
  "message": [
    {
      "id": "1",
      "customerName": "John Doe",
      "orderEmail": "john@example.com",
      "status": "pending",
      "createdAt": "2023-12-01T10:00:00Z"
    }
  ]
}
```

### 2. **Get Order By ID**

**Endpoint:** `GET /orders/:id`

**Description:** Fetches a specific order by its ID.

**Path Parameters:**
- `id` (string, required): The ID of the order.

**Example Request:**

GET /orders/:id=d64d7117-9f29-4320-9e2c-808fc4e7e8d1

**Response:**
- **200**: Returns the order object.
- **404**: Order not found.

**Example Response:**
```json
{
  "message": {
    "id": "1",
    "customerName": "John Doe",
    "orderEmail": "john@example.com",
    "status": "pending",
    "createdAt": "2023-12-01T10:00:00Z"
  }
}

```

### 3. **Delete Order By ID**

**Endpoint:** `DELETE /orders/delete/:id`

**Description:** Fetches a specific order by its ID.

**Path Parameters:**
- `id`  (string, required): The ID of the order.


**Response:**
- **200**: Order deleted successfully.
- **404**: Order not found.

**Example Request:**

DELETE /orders/delete/:id=d64d7117-9f29-4320-9e2c-808fc4e7e8d1

**Example Response:**
```json
{
  
  "message": "Order has been successfully deleted"

}

```

### 4. **Search Orders**

**Endpoint:** `GET /orders/search`

**Description:** Searches for orders using phoneNumber, orderEmail, or id.

**Query Parameters:**
- `searchTerm`  (string, required): The term to search for in `phoneNumber`, `orderEmail`, or `id`.


**Response:**
- **200**: Returns an array of matching orders.
- **404**: No matching orders found.


**Example Request:**

GET /orders/search?searchTerm=john@example.com


**Example Response:**
```json
{
  "message": [
    {
      "id": "1",
      "customerName": "John Doe",
      "orderEmail": "john@example.com",
      "phoneNumber": "1234567890",
      "status": "completed",
      "createdAt": "2023-12-01T10:00:00Z"
    }
  ]
}

```
### 5. **Update Order Status**

**Endpoint:** `UP /orders/status`

**Description:** Updates the status of a specific order.

**Path Parameters:**
- `id`  (string, required): The ID of the order.
- `status` (string, required): The new status of the order.

**Example Request:**

PATCH /orders/status?id=1&status=SHIPPED


**Response:**
- **200**: Order updated successfully.
- **404**: Order not found.

**Example Response:**
```json
{
  "message": "Order updated successfully"
}


```

### 6. **Get Sorted Orders**

**Endpoint:** `GET /orders/sorted`

**Description:**  Fetches the top 10 orders sorted by a specified field.

**Query Parameters:**
- `sortParam`  (string, optional): The field to sort by. Defaults to createdAt. Supported fields: `createdAt`, `status`, etc
- `status` (string, required): The new status of the order.


**Response:**
- **200**: Returns an array of sorted orders.
- **404**: No orders found.

**Example Request:**

GET /orders/sorted?sortParam=status


**Example Response:**
```json
{
  "message": [
    {
      "id": "1",
      "customerName": "John Doe",
      "orderEmail": "john@example.com",
      "status": "completed",
      "createdAt": "2023-12-01T10:00:00Z"
    }
  ]
}
