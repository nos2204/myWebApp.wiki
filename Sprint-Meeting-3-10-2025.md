# User story 13: Restful API Request Get
##  RESTful API
Là kiểu thiết kế API cho phép giao tiếp giữa client (ví dụ: trình duyệt, ứng dụng di động) và server thông qua giao thức HTTP.
## Phương thức GET
Dùng để lấy dữ liệu (read-only).

Không làm thay đổi dữ liệu trên server.

Thường kèm theo query parameters hoặc path parameters.

````
public function bookStore(Request $request)
    {
        
        $book = Book::all();
        $data = json_decode($book, true);
        return response()->json($data);
    }
````
# User story 14: Restful API Request Post
##  Phương thức POST 
 Được dùng để gửi dữ liệu lên server nhằm tạo mới một tài nguyên. Dữ liệu cần tạo được gửi trong phần body của request, thường ở định dạng JSON.
````
 public function postBook(Request $request)
    {
        //form value 
        //body http form value

        $bookID = $request->input('id');
        $bookName = $request->input('bookName');
        $bookCode = $request->input('bookCode');
        $bookAuthor = $request->input('bookAuthor');

 

        Book::create([
            "bookName" => $bookName,
            "bookCode" => $bookCode,
            "bookAuthor" => $bookAuthor
        ]);



        return response()->json(
            [
                'Post success ' => true,
                "bookName" => $bookName,
                "bookCode" => $bookCode,
                "bookAuthor" => $bookAuthor
            ]
        );
    }
````


