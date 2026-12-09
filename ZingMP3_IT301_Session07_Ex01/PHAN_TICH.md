# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

Danh sách ban đầu: `ZM001 -> ZM002 -> ZM003 -> ZM004 -> None`.

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
|---|---|---|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Sau vòng thứ 3, `current` đã trỏ đến `ZM004`. Nhưng `ZM004.next` là `None`, nên điều kiện `current.next is not None` sai và vòng lặp dừng. Như vậy `ZM004` chưa được đếm, kết quả chỉ là 3 thay vì 4.

## 2. Điều kiện đúng của vòng while trong count

Đổi thành `while current is not None:`. Điều kiện này cho phép đếm cả node cuối. Sau khi xử lý node cuối thì `current` mới chuyển thành `None` và dừng. Khi `head` là `None`, vòng lặp cũng tự bỏ qua.

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?

Danh sách mới tạo có `head = None`, do đó `current = None`. Cách viết cũ truy cập `current.next` ngay trong điều kiện, nhưng `None` không có thuộc tính `next`, gây `AttributeError`.

Sau khi đổi thành `while current is not None:`, điều kiện sai ngay từ đầu nên trả về `0`, không còn lỗi.

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?

Code cũ thay đổi trực tiếp `self.head` bằng câu `self.head = self.head.next`. Lúc tìm `ZM003`, nó đã đi qua `ZM001` và `ZM002`, nên `head` chuyển sang trỏ `ZM003`. Đây là lỗi vì tìm kiếm chỉ cần đọc, không được thay đổi điểm đầu danh sách.

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?

Ngay sau khi `head` bị dời, hai node đầu không bị xóa bằng lệnh nào. Tuy nhiên, không thể đi tới chúng **từ `head` hiện tại** vì liên kết chỉ có chiều từ node trước sang node sau. Nếu không còn biến nào khác giữ tham chiếu tới chúng, Python có thể thu hồi các node đó. Vì vậy không thể đảm bảo chúng vẫn còn trong bộ nhớ.

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?

Sau lần tìm trước, `head` đang ở `ZM003`. Tìm `ZM999` đi qua `ZM003` và `ZM004`, biến `position` tăng 2 lần. Khi đã duyệt hết, code cũ lại `return position` nên trả về `2`, dù không thấy mã bài. Đúng ra phải `return None`.

## 7. Vòng lặp của find viết lại với biến current

```python
def find(self, code):
    position = 0
    current = self.head
    while current is not None:
        if current.value == code:
            return position
        current = current.next
        position += 1
    return None
```

Chỉ `current` thay đổi, còn `self.head` được giữ nguyên sau mỗi lần tìm.

## 8. Big-O thời gian của count và find, kèm lý do

- `count()`: thời gian **O(n)** vì phải đi qua đủ `n` node để đếm. Bộ nhớ phụ **O(1)** do chỉ dùng `total` và `current`.
- `find(code)`: thời gian **O(n)** trong trường hợp xấu nhất (mã ở cuối hoặc không có), bởi phải so sánh tới `n` node. Trường hợp tốt nhất khi mã ở đầu là **O(1)**. Bộ nhớ phụ **O(1)** với `position` và `current`.

Hai hàm đều chỉ đọc và không làm thay đổi `head`, `tail` hay các liên kết của danh sách.
