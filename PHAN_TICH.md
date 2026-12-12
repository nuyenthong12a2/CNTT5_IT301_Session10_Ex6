# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Mã cũ chỉ gán `self.tail = node` trong nhánh hàng rỗng; nhánh `else` chỉ nối `self.tail.next = node` mà **không dời tail**.

- Lần 1 (`TK101`): hàng rỗng → `head = tail = TK101`.
- Lần 2 (`TK102`): `tail.next = TK102`, nhưng `tail` vẫn là TK101.
- Lần 3 (`TK103`): `tail.next = TK103` tức là `TK101.next = TK103`, **ghi đè** liên kết tới TK102.

```
head → [TK101] → [TK103] → None        [TK102] → None   (nút mồ côi)
tail ↗ (vẫn trỏ TK101)
```

- `head` trỏ TK101, `tail` trỏ TK101 (đúng ra phải là TK103).
- TK102 nằm ngoài chuỗi, không còn nút nào trỏ tới, nên không bao giờ được `dequeue`. `_size` vẫn đếm 3 (đã tăng 3 lần) nên `size()` báo còn đơn trong khi chuỗi chỉ có 2 nút. Vì thế lần `dequeue` thứ ba gặp `head is None` và báo "hàng đợi rỗng".

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

**Sửa `enqueue`:** đặt `self.tail = node` ở **cả hai** trường hợp:

```python
if self.tail is None:
    self.head = node
else:
    self.tail.next = node
self.tail = node
```

**Vì sao `peek()` lộ lỗi:** trước khi sửa, `tail` luôn kẹt ở TK101 (nên `peek` trả `tail.value` vô tình ra TK101, trông như đúng, vì chỉ có TK101 là đầu hàng). Sau khi sửa, `tail` là đơn **vừa vào** (TK103), nên `peek()` cũ trả TK103 thay vì TK101. Đơn sẽ đóng gói tiếp theo nằm ở `head`, không phải `tail`.

**Sửa `peek`:** `return self.head.value`.

## 3. Hàng rỗng rồi thêm 2 đơn

Chạy tay sau khi đã sửa `enqueue` và `peek` (nhưng `dequeue` chưa sửa):

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau 3 `enqueue` | TK101 | TK103 | TK101 → TK102 → TK103 |
| `dequeue` → TK101 | TK102 | TK103 | TK102 → TK103 |
| `dequeue` → TK102 | TK103 | TK103 | TK103 |
| `dequeue` → TK103 | **None** | **TK103** (treo!) | chuỗi rỗng nhưng tail còn trỏ nút cũ |
| `enqueue("TK104")` | **None** | TK104 | `tail is None` là False → rơi vào nhánh else: `TK103.next = TK104`. TK104 gắn vào **nút TK103 đã bị lấy ra**, không nằm trong chuỗi bắt đầu từ head |
| `enqueue("TK105")` | None | TK105 | TK103 → TK104 → TK105 (vẫn ngoài chuỗi của head) |
| `dequeue()` | None | | `head is None` → `IndexError("hàng đợi rỗng")` |

## 4. Sửa dequeue; tail is None

**Sửa `dequeue`:** sau khi dời head, nếu `head` thành `None` (vừa lấy nút cuối cùng) thì đưa `tail` về `None`:

```python
value = self.head.value
self.head = self.head.next
if self.head is None:
    self.tail = None
self._size -= 1
return value
```

**Vì sao `enqueue` dựa vào `tail is None`:** hàng rỗng thì head và tail cùng là `None` (bất biến của cấu trúc). `enqueue` cần `tail` để nối ở cuối, nên kiểm `tail is None` để biết có nút nào để nối vào không; nếu `tail` còn "treo" ở nút đã lấy ra thì kiểm tra này sai và nút mới bị nối vào chỗ không thuộc chuỗi.

**Vì sao test kiểm `q.tail is None` ngay sau khi lấy hết:** lúc đó giá trị `dequeue` trả về vẫn đúng, nên nếu chỉ kiểm giá trị trả về thì không phát hiện được lỗi; lỗi chỉ lộ ở lần `enqueue` kế tiếp. Kiểm `tail is None` bắt lỗi ngay tại nguồn (trạng thái nội bộ), thay vì chờ nó gây hỏng ở thao tác sau.

## 5. Big-O; nếu không có tail

| Thao tác | Độ phức tạp | Lý do |
|---|---|---|
| `enqueue` | O(1) | nối thẳng sau `tail` |
| `dequeue` | O(1) | lấy ở `head` |
| `peek` | O(1) | đọc `head.value` |
| `size` | O(1) | đọc biến đếm `_size` |

Nếu không có `tail`, `enqueue` phải duyệt từ `head` tới nút cuối mới nối được, tốn **O(n)** (n là số đơn đang chờ).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: `enqueue("A")`, `peek()`, `dequeue()` | peek = "A"; dequeue = "A"; size = 0; head, tail = None | Đúng (`test_peek_dau_hang`, `test_rong_roi_them_lai`) |
| Lấy hết rồi thêm lại: enqueue A; dequeue; enqueue X, Y; dequeue 2 lần | `tail is None` sau khi lấy hết; ra X rồi Y | Đúng (`test_rong_roi_them_lai`) |
| Peek (và dequeue) khi rỗng | `IndexError("hàng đợi rỗng")` | Đúng (`test_rong`) |
| Thêm xen kẽ lấy: enqueue A, B; dequeue; enqueue C; peek; dequeue 2 lần | dequeue = A; peek = B; sau đó B, C; size = 0 | Đúng; thứ tự FIFO A, B, C, D (`test_fifo`) |

## 7. Kết quả sau khi sửa

```
Đầu hàng: TK101 | số đơn: 3
Đóng gói: TK101 TK102 TK103
Sau khi hàng rỗng, thêm 2 đơn: TK104 TK105 | còn: 0
```

`pytest -q`: 4 passed.