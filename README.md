# Fastfood Website (Fullstack MERN)

Website đặt đồ ăn nhanh fullstack xây bằng React và Node.js. Bao gồm giao diện người dùng để xem menu, thêm giỏ hàng và đặt món, cùng khu vực admin để quản lý thực đơn và đầu bếp.

## Điểm nổi bật
- UI React với React Router, MUI, Bootstrap, styled-components.
- REST API bằng Express, kết nối MongoDB (Mongoose).
- CRUD menu và chef; luồng giỏ hàng và đặt hàng (reservation).
- Lưu ảnh tĩnh qua `/uploads`.
- Trang admin quản lý nội dung.

## Công nghệ
- Frontend: React 19, React Router, Axios, MUI, Bootstrap
- Backend: Node.js, Express, Mongoose, Multer, CORS, dotenv
- Database: MongoDB

## Tính năng
### Khách hàng
- Xem menu theo danh mục (appetizer, main course, dessert, drink).
- Xem chi tiết món ăn và món liên quan.
- Thêm vào giỏ, điều chỉnh số lượng, thanh toán.
- Form checkout gửi đơn hàng (reservation) về backend.

### Admin
- Quản lý menu: thêm, sửa, xóa.
- Quản lý chef: thêm, sửa, xóa.

## API Endpoints
Base URL: `http://localhost:3001`

- `GET /api/menus` - Lấy danh sách menu
- `GET /api/menus/:id` - Chi tiết món
- `GET /api/menus/category/:category` - Món theo danh mục (giới hạn 4)
- `POST /api/menus` - Tạo menu
- `PUT /api/menus/:id` - Cập nhật menu
- `DELETE /api/menus/:id` - Xóa menu
- `GET /api/chefs` - Danh sách chef
- `POST /api/chefs` - Tạo chef
- `PUT /api/chefs/:id` - Cập nhật chef
- `DELETE /api/chefs/:id` - Xóa chef
- `GET /api/carts?id=:cartId` - Lấy giỏ hàng theo id
- `POST /api/carts/add` - Thêm món vào giỏ
- `POST /api/carts/update-cart` - Cập nhật giỏ hàng
- `DELETE /api/carts/remove/:productId` - Xóa món khỏi giỏ
- `POST /api/reservations/add` - Tạo đơn hàng (reservation)

## Hướng dẫn chạy
### Yêu cầu
- Node.js 18+ (khuyến nghị)
- MongoDB (local hoặc Atlas)

### Backend
1. Tạo file `.env` trong `backend`:
   ```
   MONGO_URI=mongodb://localhost:27017/fastfood
   PORT=3001
   ```
2. Cài và chạy:
   ```
   cd backend
   npm install
   npm start
   ```

### Frontend
```
cd frontend
npm install
npm start
```
Frontend chạy tại `http://localhost:3000`.

## Cấu trúc thư mục
```
backend/
  app.js
  config/db.js
  controllers/
  models/
  routes/
  uploads/
frontend/
  src/
    components/
    pages/
    routes/
    layouts/
```

## Lưu ý
- Ảnh được phục vụ từ `backend/uploads`. Lưu `imageUrl` dạng path tương đối
  (ví dụ `menus/appetizers/sample.jpg`) để frontend render
  `http://localhost:3001/uploads/<imageUrl>`.
- Trạng thái giỏ hàng lưu bằng `localStorage`.
