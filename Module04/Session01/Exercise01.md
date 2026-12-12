# Chức năng xem sản phẩm
### 1. Client
- **Browser** sẽ gửi **HTTP Request**
- **URL:** http://local:8080/api/products
- **HTTP Method:** GET

### 2. Server
- **Controller:** Nhận yêu cầu tại địa chỉ *api/products*.
- **Service:** Controller gọi Service để lấy *Business Logic*.
- **Database:** Service truy cập vào một List<Product> để lấy dữ liệu.

### 3. Response
- Server đóng gói danh sách sản phẩm thành định dạng **JSON**.
- Gửi trả về Client với **Status Code: 200 OK**.

## Sơ đồ minh họa:

```Text
Client (Browser)         Server (Spring Boot)        Database (List RAM)
      |                           |                           |
      | --- GET /api/products --> |                           |
      |                           | --- getAllProducts()----->|
      |                           |                           |
      |                           | <--- List<Product>--------|
      |<--JSON Data (200 OK)------|                           |
      |                           |                           |
```