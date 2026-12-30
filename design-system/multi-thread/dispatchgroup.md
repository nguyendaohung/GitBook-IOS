# DispatchGroup

Đôi khi chúng ta có nhiều tác vụ trên nhiều luồng cần chờ chúng hoàn thành một lúc trước khi thực thi việc khác, khi đó chúng ta sử dụng DispatchGroup

Một ví dụ dễ thấy nhất là khi chúng ta lấy dữ liệu từ 2 API khác nhau về để update cho cùng một UI, khi đó chúng ta cần phải chờ data load xong từ cả 2 API trước khi update UI, trong trường hợp này sử dụng Dispatch Group là cực kì phù hợp.

```Swift
DispatchQueue.global(qos: .userInitiated).async {
            //1
            let dispatchGroup = DispatchGroup()
            
            //2
            dispatchGroup.enter()
            //3
            self.taskOne {
                print("ONE -> DONE")
                //4
                dispatchGroup.leave()
            }
            
            dispatchGroup.enter()
            self.taskTwo {
                print("TWO -> DONE")
                dispatchGroup.leave()
            }
            
            dispatchGroup.enter()
            self.taskThree {
                print("THREE -> DONE")
                dispatchGroup.leave()
            }
            
            //5
            dispatchGroup.notify(queue: .main) {
                print("ALL DONE")
            }
        }
```

Đây là một kết quả có thể xảy ra (thứ tự ONE/TWO/THREE không được bảo đảm):

```none
ONE -> DONE
TWO -> DONE
THREE -> DONE
ALL DONE
```

1. Tạo đối tượng DispatchGroup để theo dõi các tác vụ; group không phải queue và không tự thực thi task
2. Đăng ký một tác vụ đang chờ hoàn thành bằng `.enter()`&#x20;
3. Thực thi task đó
4. Thoát task ra khỏi DispatchGroup, sử dụng `.leave()`
5. Sau khi hoàn thành tất cả các task thì Group sẽ báo 1 notify về main queue (hoặc có thể bất kỳ queue nào). Cần chú ý về notify tới thread nào.

\=> Thường sử dụng để call nhiều API một lần => Ví dụ một màn cần lấy dữ liệu từ nhiều API để update UI

## Kiến thức bổ sung

### DispatchGroup: completion và error

DispatchGroup đếm work, không schedule task, không giữ result/error, không đảm bảo order hoàn thành. enter trước start async, leave đúng một lần mỗi enter, kể cả error/cancel. notify khi count về 0; wait block thread, tránh main. Nếu callback có thể không gọi, thiết kế timeout/lifetime (khoảng thời gian tồn tại), không leave nhiều lần.

```swift
let group = DispatchGroup()
for id in [1, 2, 3] {
    group.enter()
    DispatchQueue.global().async {
        defer { group.leave() }
        print("Work", id)
    }
}
group.notify(queue: .main) { print("All done") }
```

Work 1/2/3 completion order bất kỳ; All done cuối. Shared result dictionary cần lock/actor/serial queue (hàng đợi thực thi từng việc), group không bảo vệ memory. Swift Concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) async let/TaskGroup có result/error/cancellation (yêu cầu hủy tác vụ) và structured scope; dùng khi API async.

## Kiểm tra kiến thức

**Câu 1: enter/leave lệch?**

enter mà quên leave khiến group không đạt 0 và notify không chạy; leave dư vi phạm contract có thể crash. Đặt enter trước khởi tạo callback, defer leave trong callback nếu callback luôn đúng một lần. Nếu API có nhiều callback progress, chỉ leave ở completion cuối.

**Câu 2: notify vs wait?**

notify đăng ký công việc chạy sau khi group hoàn tất mà không block caller. wait block thread hiện tại tới khi group về 0 hoặc timeout; dùng sai trên main có thể treo UI, thậm chí deadlock nếu completion cần main. Với UI, chọn notify hoặc async/await; xử lý lỗi riêng.
