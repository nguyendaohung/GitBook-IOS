# Architecture, Design Pattern và Programming Paradigm

Khi thiết kế Gallery, ta phải trả lời hai câu hỏi: các module phụ thuộc nhau thế nào và giải quyết từng vấn đề lặp lại bằng kỹ thuật nào. Architecture là quyết định ở phạm vi tổ chức hệ thống; Design Pattern là lựa chọn nhỏ hơn. OOP/POP lại là cách biểu diễn code.

## Phạm vi quyết định

| Mức | Ví dụ | Câu hỏi |
| --- | --- | --- |
| Programming paradigm | OOP, POP, reactive | Biểu diễn dữ liệu/hành vi bằng kỹ thuật nào? |
| Architecture | MVC, MVVM, Clean Architecture | Tổ chức trách nhiệm và dependency giữa các thành phần ra sao? |
| Design pattern | Observer, Strategy, Adapter | Giải quyết một vấn đề thiết kế lặp lại như thế nào? |

Một feature sử dụng MVVM có thể dùng Observer để cập nhật UI và Strategy để resize ảnh; nó vẫn có thể dùng OOP/POP cho model và service. Không phải chọn một trong ba.

## So sánh qua một feature

Architecture quyết định dependency/layer và flow toàn module/app; design pattern giải quyết vấn đề thiết kế lặp lại trong phạm vi nhỏ. Programming paradigm như OOP/POP/reactive là cách biểu diễn code. Ví dụ catalog: MVVM + Clean tổ chức presentation/domain/data; Repository abstract data source; Strategy chọn cache policy; Observer nhận state; Coordinator navigation. Không bắt buộc chọn chỉ một pattern.

## Kiểm tra kiến thức

**MVVM và Singleton có đối lập?**

Không, MVVM là presentation architecture, Singleton là creational pattern; service singleton có thể được inject nhưng tránh global state.

**Clean Architecture vs MVVM?**

Clean là dependency/boundary, MVVM là Presentation; kết hợp được.

**Khi nào thêm layer?**

Khi có lý do business rule, testability, reuse, independent change; tránh layer chỉ forward call.

**Design pattern có phải framework?**

Không, là giải pháp thiết kế; framework có thể hỗ trợ implementation.

## Bài thực hành

Vẽ View → ViewModel → UseCase → Repository; tìm vị trí Strategy, Observer và DI, phân biệt chúng với kiến trúc.

**Đề cương phần:** [Phần 6. Thiết kế phần mềm và Architecture](README.md)

**Bài tiếp theo:** [SOLID: năm nguyên tắc thiết kế](solid.md)
