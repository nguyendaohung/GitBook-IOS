# Serial vs Concurency Queue

* Serial Queue (tuần tự): Các task được thực thi lần lượt, kết thúc task này mới bắt đầu task khác

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-13 at 09.37.17.png" alt=""><figcaption></figcaption></figure>

* Concurrent Queue (đồng thời): Các task có thể được lấy ra và thực thi mà không cần đợi task trước đó kết thúc

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-13 at 09.38.12.png" alt=""><figcaption></figcaption></figure>

## Kiến thức bổ sung

### Queue ordering và synchronization

```swift
let serial = DispatchQueue(label: "serial")
serial.async { print("A") }
serial.async { print("B") } // A hoàn thành block trước B
let concurrent = DispatchQueue(label: "concurrent", attributes: .concurrent)
concurrent.async { print("A") }
concurrent.async { print("B") } // completion order không đảm bảo
```

Serial queue không đồng nghĩa một thread cố định. Concurrent queue lấy work theo thứ tự enqueue nhưng execution/completion có thể overlap. Nếu block chỉ start URLSession (API Apple để thực hiện network transfer) rồi return, serial queue không serialize vòng đời request; cần async completion/TaskGroup/concatMap. Queue khác sync/async: sync chờ block hoàn thành, async enqueue rồi return. barrier (công việc độc quyền trên queue thích hợp) trên custom concurrent queue chờ work trước và exclusive trong queue.

## Kiểm tra kiến thức

**Câu 1: Vì sao main.sync từ main deadlock?**

Main thread gọi sync rồi chờ block trên main queue hoàn thành. Nhưng main queue chỉ có thể chạy block mới sau khi công việc hiện tại kết thúc; công việc hiện tại đang chờ chính block mới. Đây là circular wait. Nếu đã ở main, thực thi trực tiếp; nếu ở background, dispatch async hoặc MainActor.run phù hợp.

**Câu 2: Serial queue có tránh mọi race?**

Chỉ nếu mọi truy cập state liên quan được serialize bởi đúng queue và thao tác đa bước có scope phù hợp. Nếu code bên ngoài đọc/ghi hoặc check rồi enqueue mutation riêng, kết quả vẫn có thể stale. Với Swift Concurrency, actor giúp isolation nhưng invariant qua await vẫn cần recheck.
