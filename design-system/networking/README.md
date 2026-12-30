# 😝 NETWORKING

1. **CALL API:**&#x20;

* Tạo URL: Xác định URL API mà chúng ta muốn gọi.
* Tạo một request từ **URL** được xác định tới **API** bằng cách sử dụng **URLRequest** (hoặc các thư viện như **Alamofire** hoặc **Moya),** cung cấp các thông tin yêu cầu như HTTP method, headers, parameters,...
* Sử dụng một **session** (hoặc một thư viện như **Alamofire** hoặc Moya) để quản lý các tác vụ liên quan đến network, bao gồm việc tạo và thực thi các request.
* Gửi request: Sử dụng đối tượng URLSession (hoặc một thư viện như **Alamofire)** hoặc Moya để gửi request với completion handler để xử lý kết quả nhận được.
*   Xử lý kết quả: Trong completion handler, chúng ta cần xử lý kết quả nhận được từ API. Nếu thành công, completion handler nhận Data; sau đó ta decode bằng JSONDecoder hoặc JSONSerialization. Nếu có lỗi, chúng ta cần xử lý lỗi và hiển thị thông báo cho người dùng.

    &#x20;\=>Trong completion handler của đối tượng URLSession, chúng ta sẽ nhận được các tham số:

    * data: Đây là dữ liệu trả về từ API, dưới dạng Data; có thể parse bằng JSONSerialization hoặc JSONDecoder. Nếu không có dữ liệu trả về, giá trị của biến này sẽ là nil.
    * response: URLResponse; với HTTP cần cast sang HTTPURLResponse để lấy status code. Nó chứa các thông tin như mã trạng thái HTTP, headers,...(chứa status code success, failure)
    * error: Đối tượng Error, đại diện cho lỗi (nếu có) xảy ra trong quá trình gọi API.

**Ví dụ**:&#x20;

*   Call API bằng Swift



    <figure><img src="../.gitbook/assets/Screen Shot 2023-02-22 at 12.29.05.png" alt=""><figcaption></figcaption></figure>
* Call Api bằng Alamofire:&#x20;

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-22 at 12.36.28.png" alt=""><figcaption></figcaption></figure>

2. **PARSE JSON:**

Trong Swift, để parse dữ liệu JSON, chúng ta có thể sử dụng các cách sau:

* Sử dụng **JSONSerialization**: đây là một cách đơn giản để parse JSON thành đối tượng Foundation object như NSArray, NSDictionary, hoặc NSNumber. Ví dụ:

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-22 at 12.39.12.png" alt=""><figcaption></figcaption></figure>

* Sử dụng **Codable** cùng JSONDecoder: đây là một cách đơn giản hơn để decode JSON thành các đối tượng Swift, bằng cách tạo một struct hoặc class tương ứng với đối tượng JSON. Ví dụ:

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-22 at 12.40.00.png" alt=""><figcaption></figcaption></figure>

* Sử dụng **SwiftyJSON**: đây là một thư viện Swift dễ sử dụng để parse và truy cập dữ liệu JSON. Ví dụ:

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-22 at 12.40.43.png" alt=""><figcaption></figcaption></figure>

## Kiến thức bổ sung

* [HTTP METHOD](http-method.md)
* [REST API: URLSession, Alamofire và Moya](api-client.md)
* [Network.framework và NetworkExtension (VPN)](network-vpn.md)
* [Speed Test](speed-test.md)

Lưu ý: request transport thành công không có nghĩa HTTP hoặc nghiệp vụ thành công. Cần kiểm tra status code, decode response, phân biệt lỗi mạng/lỗi server và xử lý cancellation. Trình tự thực hiện và ví dụ đầy đủ nằm ở bài REST API ở trên.
