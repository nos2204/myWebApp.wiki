# User Story 2: Controllers
## Controllers
Định nghĩa & vai trò

Controller (Bộ điều khiển): Lớp trung gian giữa HTTP Request và Response. Nó:

Nhận dữ liệu từ Router (URL, tham số, form…).

Gọi Model/Service để xử lý (truy vấn DB, nghiệp vụ, xác thực).

Trả về Response: View (HTML), JSON, Redirect, File…

Nguyên tắc: Controller “mảnh mai” (mỏng), không viết HTML, không nhồi quá nhiều nghiệp vụ (đưa qua Service/Form Request).
### Code
````php
class UserController extends Controller {
    public function getUser($id) {
        $user = User::find($id);
        return view('user.profile', ['user' => $user]);
    }
}

````
# User Story 3: View
## View (Giao diện hiển thị):

Tệp Blade (.blade.php) chứa HTML + cú pháp Blade để hiển thị dữ liệu do Controller truyền sang.

Nguyên tắc: View không truy vấn DB, chỉ nhận dữ liệu & render.

Luồng chuẩn: Browser → Router → Controller → (Model/Service) → View → HTML trả về.
### Code
````<!DOCTYPE html>
<html>
<head><title>Thông tin người dùng</title></head>
<body>
   <h1>Xin chào {{ $user->name }}</h1>
</body>
</html>
````
## Database Migration
Migration: quản lý cấu trúc CSDL bằng code (tạo bảng, thêm cột...).
Seeder: sinh dữ liệu mẫu (user, product...).
### Code
````
public function up() {
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

public function down() {
    Schema::dropIfExists('users');
}
````


