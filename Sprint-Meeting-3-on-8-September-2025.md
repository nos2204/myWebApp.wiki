
# User Story 5:  Route (Ánh xạ)
 là thiết lập đường dẫn (URL) để ứng dụng biết khi người dùng truy cập vào đường dẫn đó thì sẽ hiển thị nội dung hoặc thực hiện hành động gì

Ví dụ:

/home — là route dẫn đến trang chủ.

/about — là route dẫn đến trang giới thiệu.

/product/123 — là route dẫn đến trang chi tiết sản phẩm có ID là 123.

```
Route::get('/', 'App\Http\Controllers\ThuVienController@welcome');
```


# User Story 6:  Controllers (Bộ điều khiển)

```
class ThuVienController extends Controller
{
    public function welcome(){

        $name = [
                ["Ban 01", "lop Web", "Truong Phenikaa"], 
                ["Ban 02", "lop Web", "Truong Phenikaa"]
                ];
        return view('thuvien', compact('name'));
    }
}
```
# User Story 7: View

```
<div class="row">

    @for($i = 0; $i < 2; $i++)
        <div class="row">
            @for($j = 0; $j < 2; $j++)
                <div class="col">
                    {{$name[$i][$j]}}
                </div>
            @endfor
        </div>
    @endfor

</div>
```
# Review

![alt](https://github.com/nos2204/myWebApp/blob/main/img/Son_MVC.png)