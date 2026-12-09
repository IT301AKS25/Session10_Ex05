# PHÂN TÍCH LỖI: CHỒNG PHIẾU XUẤT KHO CÀI BẰNG CHUỖI NÚT

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

Sau khi thực hiện:

- `push("PX01")`
- `push("PX02")`
- `push("PX03")`

Chuỗi nút có cấu trúc:

```text
head
 |
 v
[PX03] -> [PX02] -> [PX01] -> None
```

PX03 nằm ở đầu chuỗi vì được thêm vào sau cùng.

Trong code cũ, phương thức `pop()` chỉ đọc giá trị của `head` mà không chuyển `head` sang nút tiếp theo.

Vì vậy, sau lần pop đầu tiên, `head` vẫn trỏ đến PX03. Những lần pop tiếp theo vẫn trả về PX03.

## 2. Sửa pop; thứ tự các dòng

Cần bổ sung hai thao tác quan trọng:

```python
value = self.head.value
self.head = self.head.next
self._size -= 1
return value
```

Thứ tự thực hiện:

1. Đọc và lưu giá trị nút đầu tiên.
2. Chuyển `head` sang nút tiếp theo.
3. Giảm số lượng phần tử `_size` đi 1.
4. Trả về giá trị đã lưu.

Nếu chuyển `head` trước khi đọc giá trị, chương trình sẽ bỏ qua nút đầu tiên và không lấy được phiếu cần xử lý.

## 3. Nút PX03 cũ sau khi sửa

Sau khi thực hiện `self.head = self.head.next`, head chuyển sang nút PX02.

Nút PX03 không còn được tham chiếu từ chuỗi ngăn xếp. Nếu không có tham chiếu nào khác, Python sẽ tự động thu hồi bộ nhớ của nút này thông qua cơ chế quản lý bộ nhớ.

## 4. peek trả None

`peek()` trả về None khi ngăn xếp rỗng là sai đặc tả.

Theo yêu cầu, khi ngăn xếp rỗng, `peek()` phải báo:

```python
raise IndexError("ngăn xếp rỗng")
```

Nếu trả về None, màn hình quầy có thể hiểu nhầm None là mã phiếu hợp lệ và hiển thị thông tin không chính xác thay vì thông báo ngăn xếp đã hết.

## 5. Big-O; vì sao cần \_size

| Phương thức | Big-O | Giải thích             |
| ----------- | ----- | ---------------------- |
| push()      | O(1)  | Thêm nút vào đầu chuỗi |
| pop()       | O(1)  | Xóa nút đầu chuỗi      |
| peek()      | O(1)  | Lấy giá trị nút đầu    |
| size()      | O(1)  | Trả về biến \_size     |

Cần sử dụng `_size` để lưu số lượng phần tử hiện tại.

Nếu không có `_size`, mỗi lần gọi `size()` phải duyệt toàn bộ chuỗi nút để đếm, có độ phức tạp O(n).

Khi push thì tăng `_size` lên 1, khi pop thì giảm `_size` đi 1. Nhờ đó có thể lấy số lượng phiếu trong O(1).

## 6. Bộ dữ liệu thử

| Dữ liệu                           | Kết quả mong đợi                  |
| --------------------------------- | --------------------------------- |
| Chồng có 1 phiếu A, thực hiện pop | Trả về A, chồng rỗng, size = 0    |
| Thực hiện pop khi chồng rỗng      | Báo IndexError("ngăn xếp rỗng")   |
| Push A, pop A, push B, pop        | Trả về B, size = 0                |
| Push A, thực hiện peek hai lần    | Cả hai lần đều trả về A, size = 1 |

## 7. So sánh SlipStack và ArrayStack

| Tiêu chí    | SlipStack                         | ArrayStack                         |
| ----------- | --------------------------------- | ---------------------------------- |
| Cấu trúc    | Linked List                       | Python List                        |
| Vị trí đỉnh | head                              | Cuối list                          |
| push        | O(1)                              | O(1) trung bình                    |
| pop         | O(1)                              | O(1)                               |
| peek        | O(1)                              | O(1)                               |
| size        | O(1)                              | O(1)                               |
| Bộ nhớ      | Mỗi Node cần thêm tham chiếu next | List có thể cấp phát dư dung lượng |

SlipStack sử dụng chuỗi nút, mỗi nút chứa giá trị và tham chiếu đến nút tiếp theo. Cách này không cần mảng liên tục nhưng tốn thêm bộ nhớ cho mỗi Node.

ArrayStack sử dụng list Python, dễ triển khai và truy cập thuận tiện nhưng có thể cấp phát dư dung lượng để tối ưu thao tác thêm phần tử.

**Kết luận:** Cả hai cách đều phù hợp để cài đặt Stack. SlipStack sử dụng bộ nhớ linh hoạt theo số nút, còn ArrayStack có ưu điểm về tính đơn giản và hiệu quả truy cập bộ nhớ.
