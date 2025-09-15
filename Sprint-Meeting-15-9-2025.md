# User story 7: Database mode
 Database model (mô hình cơ sở dữ liệu) là cách tổ chức, cấu trúc và định nghĩa các mối quan hệ giữa các phần tử dữ liệu trong một hệ quản trị cơ sở dữ liệu. Nói cách khác, nó là kiến trúc logic mô tả cách dữ liệu được lưu trữ, truy xuất và quản lý trong cơ sở dữ liệu.

**Các thành phần chính trong database model:**

Bảng (Table) – lưu trữ dữ liệu theo hàng và cột (trong mô hình quan hệ).

Thuộc tính (Attribute) – các cột trong bảng, đại diện cho thông tin chi tiết.

Thực thể (Entity) – một đối tượng cụ thể trong code (ví dụ: sinh viên, sản phẩm...).

Quan hệ (Relationship) – mô tả mối liên kết giữa các thực thể.

## Code

```
use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    public $fillable =[
        'bookID',
        'bookName',
        'NXB',
    ];
}
```
# User Story 8: Migration
## Miêu tả
Migration (di chuyển, chuyển đổi) là quá trình chuyển dữ liệu, hệ thống, hoặc nền tảng từ nơi này sang nơi khác — thường với mục tiêu nâng cấp, tối ưu, hoặc thay đổi công nghệ.

## Code
```
php artisan make:migration create_books_table

```

Code
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('books', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('bookID');
            $table->string('bookName');
            $table->string('NXB');
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('books');
    }
};


```

# User story 9: ORM

## Miêu tả

ORM là một kỹ thuật lập trình cho phép bạn làm việc với cơ sở dữ liệu quan hệ (như MySQL, PostgreSQL, SQL Server…) bằng cách sử dụng các đối tượng trong ngôn ngữ lập trình thay vì phải viết các câu lệnh SQL thủ công.

## Thực hiện

* Bước 1: key generate
```
php artisam key:generate

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan key:generate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Application key set successfully.  
```

* Bước 2: migrate
```
php artisan migrate

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan migrate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Running migrations.  

  2025_09_15_011318_create_books_table ................................................................................................. 6.74ms DONE

```
* Bước 3: db:seed

Dữ liệu trong databaseseeder

```
php artisan db:seed

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan db:seed
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Seeding database.  
```

# Review

## Read Controller
```
public function book(){
        //Read in CRUD
        $books = Book::All();

        return view('books', compact('books'));
    }


```
## View 
```
<div>

    {{ $books }}
    <p>===========================================</p>

    @foreach($books as $book)
        <div class="row">
            {{$book->bookID}}
        </div>
        <div class="row">
            {{$book->bookName}}
        </div>
        <div class="row">
            {{$book->NXB}}
        </div>
    @endforeach
</div>
```
## Route
```
Route::get('/book', 'App\Http\Controllers\ThuVienController@book');
```
# Screenshot

![alt](https://github.com/nos2204/myWebApp/blob/main/img/Son_ORM.png)