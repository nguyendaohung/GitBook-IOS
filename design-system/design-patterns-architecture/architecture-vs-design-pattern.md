# Architecture, Design Pattern và Programming Paradigm

Architecture (kiến trúc phần mềm) nói về cách tổ chức các thành phần của hệ thống và chúng phụ thuộc nhau như thế nào. Design Pattern (mẫu thiết kế) giải quyết một vấn đề cụ thể thường lặp lại trong quá trình thiết kế. Ví dụ, MVVM (Model–View–ViewModel, kiến trúc lớp trình bày) tổ chức màn hình, còn Observer (bên nhận sự kiện) có thể được dùng bên trong MVVM để quan sát thay đổi.

## Phạm vi quyết định

| Mức | Ví dụ | Câu hỏi |
| --- | --- | --- |
| Programming paradigm | OOP, POP, reactive | Biểu diễn dữ liệu/hành vi bằng kỹ thuật nào? |
| Architecture | MVC, MVVM, Clean Architecture | Tổ chức trách nhiệm và dependency giữa các thành phần ra sao? |
| Design pattern | Observer, Strategy, Adapter | Giải quyết một vấn đề thiết kế lặp lại như thế nào? |

Một feature sử dụng MVVM có thể dùng Observer để cập nhật UI và Strategy (mẫu thay đổi thuật toán qua contract) để resize ảnh; nó vẫn có thể dùng OOP/POP (lập trình hướng giao thức) cho model và service. Không phải chọn một trong ba.

## So sánh qua một feature

Architecture quyết định dependency/layer và flow toàn module/app; design pattern giải quyết vấn đề thiết kế lặp lại trong phạm vi nhỏ. Programming paradigm như OOP/POP/reactive là cách biểu diễn code. Ví dụ catalog: MVVM + Clean tổ chức presentation/domain/data; Repository (ranh giới truy xuất dữ liệu) abstract data source; Strategy chọn cache (bộ nhớ đệm) policy; Observer nhận state; Coordinator (đối tượng điều phối điều hướng) navigation. Không bắt buộc chọn chỉ một pattern.

## Chọn quyết định ở đúng cấp

Architecture là cách phân ranh giới và luồng dependency toàn feature/app. Design Pattern là giải pháp lặp lại cho vấn đề cục bộ, như Strategy thay thuật toán hay Observer nhận sự kiện. MVVM và Clean có thể phối hợp: MVVM điều phối UI state, Clean đặt quy tắc dependency giữa domain/data/presentation. Không nhân bản lớp chỉ để dán nhãn pattern.

## Kiểm tra kiến thức

### 1. Clean Architecture vs MVVM?

MVVM là cách tổ chức presentation: View render state, ViewModel (thành phần xử lý state và intent cho View) xử lý intent và phối hợp dependency. Clean Architecture (tổ chức lớp với quy tắc phụ thuộc hướng vào nghiệp vụ) là quy tắc tổ chức nhiều lớp với domain độc lập chi tiết framework. Có thể dùng ViewModel gọi UseCase, UseCase gọi Repository protocol; infrastructure implement repository. Feature đơn giản có thể không cần mọi lớp.

### 2. Khi nào thêm layer?

Thêm khi có trách nhiệm độc lập hoặc boundary cần test/thay đổi: ví dụ nhiều nguồn dữ liệu, logic entitlement hoặc reuse use case. Nếu UseCase chỉ gọi repository rồi return không có policy riêng và team không cần abstraction đó, cân nhắc bỏ. Chọn vừa đủ để dễ hiểu và dễ thay đổi.

### Câu hỏi ôn tập bổ sung

**MVVM và Singleton có đối lập?**

Không, MVVM là presentation architecture, Singleton là creational pattern; service singleton có thể được inject nhưng tránh global state.

**Design pattern có phải framework?**

Không, là giải pháp thiết kế; framework có thể hỗ trợ phần triển khai.

## Bài thực hành

Vẽ View → ViewModel → UseCase → Repository; tìm vị trí Strategy, Observer và DI, phân biệt chúng với kiến trúc.

**Đề cương phần:** [Phần 6. Thiết kế phần mềm và Architecture](README.md)

**Bài tiếp theo:** [SOLID: năm nguyên tắc thiết kế](solid.md)
