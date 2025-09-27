Giới thiệu
Dự án minh họa cách **xác thực người dùng** bằng **JSON Web Token (JWT)** trong Node.js và MongoDB.

Ứng dụng này cho phép:
- Đăng ký tài khoản (Register)
- Đăng nhập để lấy token (Login)
- Sử dụng token để truy cập API bảo vệ (Profile)
- Quản lý thời gian sống của token (token hết hạn)
- Node.js >= 14
- MongoDB (đã cài và chạy, ví dụ MongoDB Community Server)
- Công cụ kiểm thử API (Postman)

---
Cài đặt dependencies
```bash
npm install

Chạy ứng dụng
node app.js

API Endpoints
Base URL:
http://localhost:3000/api/auth
Phương thức	Endpoint	Mô tả	Bảo vệ
POST	/register	Đăng ký user mới	Không
POST	/login	Đăng nhập, nhận JWT token	Không
GET	/profile	Truy cập thông tin user	Có (cần token)

Đăng ký (Register)
Method: POST
URL:
http://localhost:3000/api/auth/register
Body → raw → JSON:
{
  "username": "admin",
  "email": "abc@example.abc",
  "password": "12345"
}

Đăng nhập (Login)
Method: POST
URL:
http://localhost:3000/api/auth/login
Tab Body → raw → JSON:
{
  "email": "abc@example.abc",
  "password": "12345"
}

Truy cập Profile (cần token)
Method: GET
URL:
http://localhost:3000/api/auth/profile
Tab Authorization → chọn Bearer Token
Dán token lấy được ở bước login vào ô Token
Nhấn Send

Test token hết hạn
Mở file routes/auth.js và sửa dòng tạo token:
const token = jwt.sign({ id: user._id }, 'secretKey', { expiresIn: '60s' });
Chay lai node.js
Login lại để lấy token mới.
Gửi GET /profile với token mới → OK
Chờ >60 giây và gửi lại request → nhận được lỗi:
{
  "error": "Invalid token"
}