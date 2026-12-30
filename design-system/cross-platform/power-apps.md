# Microsoft Power Apps và Power Fx

Power Apps là nền tảng Low-code hỗ trợ xây dựng ứng dụng nghiệp vụ như biểu mẫu, quản lý danh sách và quy trình nội bộ. Canvas App và Model-driven App có cách xây dựng giao diện khác nhau. Chúng ta sẽ tìm hiểu dữ liệu, Power Fx, quyền truy cập và giới hạn khi xử lý tập dữ liệu lớn.

## Cách hoạt động

Trước khi kéo thả UI, xác định data source và role truy cập. Canvas app liên kết control với formula (Power Fx), còn Model-driven dựa nhiều vào Dataverse model. Với dữ liệu lớn, kiểm tra công thức có delegation (đẩy xử lý truy vấn về data source) tới source không; client-side (xử lý ở phía ứng dụng) filtering có thể không nhìn thấy toàn bộ dữ liệu.

## Các khái niệm và cách sử dụng

Power Apps là low-code platform. Canvas App thiết kế giao diện/control và formula linh hoạt; Model-driven App dựa trên Dataverse data model/process. Data source có thể Dataverse, SharePoint, SQL hoặc connector khác; CV không xác định loại app/source.

### Power Fx

```text
Filter(Materials, Quantity < MinimumQuantity)
LookUp(Materials, ID = selectedID)
Patch(Materials, Defaults(Materials), {Name: inputName.Text, Quantity: 10})
```

Ví dụ minh họa tên table/control; kiểm tra schema (cấu trúc và quy tắc dữ liệu) và locale formula separator thực tế.

* Filter trả table, LookUp trả record/giá trị đầu tiên, Patch tạo/sửa record, Collect/ClearCollect quản lý collection, Set global variable, UpdateContext screen context.
* Gallery, Form, validation, SubmitForm/OnSuccess/OnFailure; navigation và loading/error.
* Delegation: connector chỉ thực thi server-side (xử lý ở phía backend) một số operation; non-delegable formula có thể chỉ xử lý tập record giới hạn → kết quả thiếu. Chọn delegable filter/index, không tăng limit để che lỗi.
* Database: primary key, foreign key, relationship (quan hệ giữa các bản ghi), quantity validation, concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) update; backend/Dataverse security role và connector permission, không dựa vào hidden control.
* Development/test/prod environment, solution, connection reference, documentation, versioning và UAT.

**Liên hệ:** Power Apps Planning – supply planning, raw materials, quantity/storage, database/UI design và tài liệu. Cần xác nhận data source, loại app, formula thực tế trước phỏng vấn.

## Power Apps chuyên sâu

### Data model và app type

Canvas app linh hoạt layout/formula, Model-driven app dựa Dataverse tables/forms/views/business process. Chọn theo nghiệp vụ, connector, licensing và security. Ví dụ planning: Material(id, name, unit), Stock(materialID, locationID, quantity), Plan(id, materialID, requiredQty, dueDate). Primary/foreign key, relationship, validation và audit. Không dùng display name làm ID; quantity phải validate server-side.

### CRUD bằng Power Fx (Canvas)

```text
// Gallery.Items
Filter(Materials, StartsWith(Name, SearchBox.Text))

// Save button.OnSelect
If(
    Value(QuantityInput.Text) < 0,
    Notify("Quantity must be non-negative", NotificationType.Error),
    IfError(
        Patch(
            Materials,
            Defaults(Materials),
            {Name: NameInput.Text, Quantity: Value(QuantityInput.Text)}
        ),
        Notify("Save failed", NotificationType.Error),
        Notify("Saved", NotificationType.Success)
    )
)
```

Ví dụ minh họa table/control và locale dấu phân cách; field/schema tùy connector. Production validate empty/numeric/permissions, disable duplicate submit, handle server error. Edit form: EditForm/NewForm, SubmitForm, OnSuccess/OnFailure, ResetForm; Patch cho update subset/multi-record theo connector. Gallery chọn record, LookUp lấy một record, Filter trả table, SortByColumns sắp xếp.

### Delegation và performance

Power Apps có delegation: connector thực thi query server-side nếu hỗ trợ; non-delegable query chỉ xử lý giới hạn local records, có thể trả kết quả sai/thiếu. Không dùng ClearCollect toàn bảng lớn để tránh delegation. Chọn delegable predicates theo connector, index/keys phù hợp, paging/query server. Monitor tool xem network/formula/performance. Concurrent updates stock cần backend (máy chủ cung cấp dữ liệu và nghiệp vụ) concurrency/transaction, không chỉ client tính quantity = old + delta.

### Security và ALM

Dataverse security role/record access hoặc connector permission theo source, không dùng hidden control thay authorization (kiểm tra quyền truy cập). Connection credentials do platform quản lý, không ghi cố định secret. Environment dev/test/prod, solution, connection reference/environment variables, export/import, UAT và versioning. Backup/restore và migration (nâng cấp cấu trúc dữ liệu) schema theo source. Power Automate có thể orchestrate workflow/approval nếu dự án dùng; không mặc định.

## Ứng dụng low-code vẫn cần dữ liệu và quyền rõ

Canvas app tự bố trí UI và dùng Power Fx; model-driven app dựa trên Dataverse model/form/view. Với list lớn, delegation quyết định filter/sort có được thực hiện ở server hay chỉ trên tập record giới hạn tải về. UI hide button chỉ convenience; role/record permission nằm ở data source/backend và phải được thực thi tại đó.

## Kiểm tra kiến thức

### 1. Delegation warning có nghiêm trọng?

Có thể làm kết quả sai với dataset lớn: biểu thức không delegable chỉ xử lý tập record client giới hạn theo cấu hình, không phải toàn bộ bảng. Dùng hàm/data source có delegation hỗ trợ, filter server-side và test với dữ liệu vượt giới hạn. Không tăng limit để thay thiết kế query.

### 2. Hidden button có đảm bảo security?

Không. User có thể truy cập data qua các API (giao diện giao tiếp giữa các thành phần/hệ thống) hoặc app khác với credential (thông tin chứng thực) được cấp. Data source/Dataverse phải enforce role, row-level/field-level permissions. Hide/disable button giúp UI rõ nhưng không thay authorization. Test account không quyền gọi operation trực tiếp.

### 3. Hai user cùng update stock?

Nếu cả hai đọc stock 10 rồi ghi 9, có thể mất một decrement. Cần transaction/concurrency policy backend hoặc Dataverse API theo nghiệp vụ, version/check-and-update. Power Fx UI không thể tự đảm bảo atomic update giữa người dùng chỉ qua Patch; thiết kế validation và conflict (xung đột thay đổi) response.

### Câu hỏi ôn tập bổ sung

**Canvas vs Model-driven?**

Canvas UI linh hoạt; model-driven theo Dataverse model/process.

**Filter vs LookUp?**

Filter trả nhiều record, LookUp trả record đầu tiên phù hợp.

**Vì sao dữ liệu filter thiếu?**

Delegation limit/connector support; chuyển query delegable/server-side.

**Patch vs SubmitForm?**

Patch direct record update, SubmitForm dùng form validation/lifecycle.

**Delegation có giống pagination không?**

Delegation quyết định query chạy server hay local subset; pagination chỉ cách lấy từng page, cần delegable query/connector support.

## Bài thực hành

- Material gallery + search delegable, create/edit form, validation, test permission/duplicate/large dataset; viết sơ đồ data model và UAT cases.
- Tạo form nhập kho minh họa với validation, filter/delegation và role truy cập, không dùng dữ liệu thật.

**Học xong?** [Ôn tập tổng hợp](../question-interview.md).

**Bài trước:** [React Native, JavaScript và Axios](react-native.md)

**Bài tiếp theo:** [🥳 ENGLISH INTERVIEW](../english-interview.md)
