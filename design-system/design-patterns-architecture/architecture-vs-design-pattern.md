# Architecture vs Design Pattern

* Architecture trong iOS sử dụng Swift: Trong iOS, có nhiều architecture khác nhau mà các nhà phát triển có thể sử dụng, bao gồm MVC (Model-View-Controller), MVVM (Model-View-ViewModel), VIPER, vv. Chúng ta cần chọn một architecture phù hợp với yêu cầu của dự án và tạo ra một cấu trúc dễ quản lý, dễ mở rộng và dễ bảo trì.
* Design Pattern trong iOS sử dụng Swift: Cũng giống như trong lập trình chung, trong iOS cũng có nhiều design pattern khác nhau mà các nhà phát triển có thể sử dụng, bao gồm Singleton, Factory, Decorator, vv. Chúng ta cần chọn design pattern phù hợp với yêu cầu của dự án và tạo ra một giải pháp tổng quan cho vấn đề đang gặp phải.

Giống nhau: chúng đều là pattern. Mục đích là giải quyết 1 cấu trúc phức tạp thành những phần nhỏ đơn giản hơn

Khác nhau: ở một mức cao, chúng ta sử dụng architect pattern để giải quyết. Ở một mức độ thấp hơn, chúng ta sử dụng design pattern. Mức độ cơ bản nhất (implememtation level), chúng ta sử dụng programming paradigms

## Kiến thức bổ sung

### So sánh qua một feature

Architecture quyết định dependency/layer và flow toàn module/app; design pattern giải quyết vấn đề thiết kế lặp lại trong phạm vi nhỏ. Programming paradigm như OOP/POP/reactive là cách biểu diễn code. Ví dụ catalog: MVVM + Clean tổ chức presentation/domain/data; Repository (ranh giới truy xuất dữ liệu) abstract data source; Strategy chọn cache (bộ nhớ đệm) policy; Observer nhận state; Coordinator (đối tượng điều phối điều hướng) navigation. Không bắt buộc chọn chỉ một pattern.

## Kiểm tra kiến thức

**Câu 1: Clean Architecture vs MVVM?**

MVVM là cách tổ chức presentation: View render state, ViewModel xử lý intent và phối hợp dependency. Clean Architecture là quy tắc tổ chức nhiều lớp với domain độc lập chi tiết framework. Có thể dùng ViewModel gọi UseCase, UseCase gọi Repository protocol; infrastructure implement repository. Feature đơn giản có thể không cần mọi lớp.

**Câu 2: Khi nào thêm layer?**

Thêm khi có trách nhiệm độc lập hoặc boundary cần test/thay đổi: ví dụ nhiều nguồn dữ liệu, logic entitlement hoặc reuse use case. Nếu UseCase chỉ gọi repository rồi return không có policy riêng và team không cần abstraction đó, cân nhắc bỏ. Chọn vừa đủ để dễ hiểu và dễ thay đổi.
