# Architectures

* [MVC](mvc.md)
* [MVP](mvp.md)
* [MVVM](mvvm.md)
* [VIP](vip.md)
* [VIPER](viper.md)

## Kiểm tra kiến thức

**Câu 1: Một app có thể dùng MVC và MVVM cùng lúc?**

Có, nhất là migration từng module. Giữ boundary domain/repository thống nhất, adapter phù hợp UIKit/SwiftUI. Tránh hai model cùng sở hữu một state gây inconsistency. Chọn module migration dựa trên bug/change frequency và kiểm thử, không rewrite toàn app chỉ vì tên kiến trúc.
