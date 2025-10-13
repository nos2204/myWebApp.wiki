# User story 10: Middleware
Middleware là các lớp trung gian xử lý request trước khi nó đến controller, hoặc xử lý response trước khi trả về trình duyệt. Bạn có thể dùng middleware để kiểm tra người dùng đã đăng nhập, phân quyền, log thông tin, hoặc lọc IP,...
## Code
````
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class CheckAge
{
    public function handle(Request $request, Closure $next)
    {
        if ($request->age < 18) {
            return redirect('no-access');
        }

        return $next($request);
    }
}
````
# User story 11: Authentication
Authentication (xác thực) dùng để kiểm tra danh tính người dùng: đăng ký, đăng nhập, và bảo vệ route.
## Code
```` 
Route::get('/', function () {
    return view('welcome');
});

Route::middleware(['auth'])->group(function () {
    Route::get('/dashboard', function () {
        return view('dashboard');
    })->name('dashboard');
});

require __DIR__.'/auth.php';
````
# User story 12: Blade temple
Blade là template engine mạnh mẽ của Laravel. Nó cho phép nhúng logic PHP vào trong HTML một cách rõ ràng, dễ đọc.

## Code
````
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title', 'Trang mặc định')</title>
    <link rel="stylesheet" href="{{ asset('css/app.css') }}">
</head>
<body>

    <div class="container">
        <h1>Trang Laravel</h1>

        {{-- Nội dung thay đổi của từng trang --}}
        @yield('content')
    </div>

    <footer>
        <p>© 2025 - Laravel Blade Template</p>
    </footer>

</body>
</html>
````

