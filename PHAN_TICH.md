# Phân tích và thiết kế: quầy thu ngân Co.opmart

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hai quầy | Chọn `1` (`str`) | In danh sách quầy 1 và quầy 2 dạng `101 -> ... -> None` | Quầy rỗng vẫn in `Quầy <k>: None` |
| 2. Khách vào quầy | Chọn `2`, nhập quầy `1` hoặc `2` (`str`) | `Khách số <n> vào quầy <k>.` (quầy mới nhận thêm vào `tail`) | Quầy khác `1`, `2` (vd `3`, `0`, `a`, rỗng): `Lỗi: Quầy phải là 1 hoặc 2` |
| 3. Đóng quầy 2, chuyển khách | Chọn `3`, chọn giải pháp `1` hoặc `2` (`str`) | `Đã chuyển <k> khách sang quầy 1.` (quầy 2 thành `None`, quầy 1 giữ thứ tự tăng dần) | Chọn giải pháp khác `1`, `2`: `Lựa chọn không hợp lệ.`; quầy 2 rỗng: `Đã chuyển 0 khách sang quầy 1.` |
| 4. Phục vụ khách | Chọn `4`, nhập quầy `1` hoặc `2` (`str`) | `Quầy <k> phục vụ khách số <n>.` | Quầy trống: `Lỗi: Quầy <k> không có khách`; sai số quầy: `Lỗi: Quầy phải là 1 hoặc 2` |
| 5. Đo so sánh hai giải pháp | Chọn `5` (`str`) | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms)` với `n = 500, 1000, 2000` | Không có dữ liệu nhập thêm |
| 6. Thoát | Chọn `6` (`str`) | `Co.opmart cảm ơn quý khách!` và kết thúc | Nhập ngoài `1..6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

```text
Khởi tạo store = make_store()
Lặp vô hạn:
    In menu 1..6
    Đọc choice
    Nếu choice == "1": in quầy 1 và quầy 2
    Nếu choice == "2": đọc số quầy -> gọi join(store, quầy); nếu ValueError -> in "Lỗi: ..."
    Nếu choice == "3": in menu giải pháp (1-2), đọc sub -> gọi merge_v1 hoặc merge_v2 -> in số khách đã chuyển
    Nếu choice == "4": đọc số quầy -> gọi serve(store, quầy); nếu ValueError -> in "Lỗi: ..."
    Nếu choice == "5": gọi benchmark((500, 1000, 2000)) -> in bảng kết quả
    Nếu choice == "6": in lời chào và thoát vòng lặp
    Ngược lại: báo lựa chọn không hợp lệ
```

## 3. Hai giải pháp

Gọi $n$ là số khách ở quầy 1 (`a`), $m$ là số khách ở quầy 2 (`b`). Cả hai giải pháp đều chuyển trực tiếp node (không tạo `Node`, không dùng `list`).

### Giải pháp 1

- **Ý tưởng:** Tách lần lượt từng node ở đầu quầy 2 (`b.head`), sau đó duyệt từ đầu quầy 1 (`a.head`) để tìm đúng vị trí và chèn node đó vào.
- **Minh họa con trỏ trên dữ liệu mẫu** (`a: 101 -> 104 -> 105 -> 109`, `b: 103 -> 106 -> ...`):
  - Bước 1: Tách `103` khỏi `b` (`b.head` sang `106`). Duyệt `a` từ `101`, thấy `101 <= 103 < 104` nên trỏ `103.next = 104`, `101.next = 103`.
  - Bước 2: Tách `106` khỏi `b`, duyệt lại từ `a.head` (`101 -> 103 -> 104 -> 105`), chèn sau `105`. Lặp đến khi `b.head` là `None`, đặt `b.tail = None`.
- **Mã giả:**
  ```text
  nếu b.head rỗng: trả về 0
  moved = 0
  khi b.head != None:
      node = b.head; b.head = b.head.next; node.next = None; moved += 1
      nếu a.head == None: a.head = a.tail = node
      ngược lại nếu node.value < a.head.value: node.next = a.head; a.head = node
      ngược lại:
          prev = a.head
          khi prev.next != None và prev.next.value <= node.value: prev = prev.next
          node.next = prev.next; prev.next = node
          nếu node.next == None: a.tail = node
  b.tail = None
  trả về moved
  ```
- **Số node phải đi qua:** Với mỗi trong $m$ node của `b`, phải duyệt lại từ đầu `a` (kích thước tăng dần từ $n$ lên $n+m$). Trường hợp xen kẽ hoặc lớn hơn dần phải đi qua khoảng $m \cdot n + \frac{m(m-1)}{2}$ node $\Rightarrow O(m(n + m))$ (khi $m = n$ là $O(n^2)$).

### Giải pháp 2

- **Ý tưởng:** Vì hai hàng chờ đều đã tăng dần sẵn, dùng 2 con trỏ `pa` (trên `a`) và `pb` (trên `b`) đi song song một lượt. Ở mỗi bước chọn node có giá trị nhỏ hơn nối vào `tail` của danh sách kết quả; khi một bên hết thì nối thẳng phần còn lại của bên kia.
- **Minh họa con trỏ trên dữ liệu mẫu** (`a: 101 -> 104 -> 105 -> 109`, `b: 103 -> 106 -> 107 -> 108 -> 110`):
  - Khởi tạo: `pa = 101`, `pb = 103`. Vì `101 <= 103`, chọn `merged_head = 101`, `tail = 101`, `pa` tiến sang `104`.
  - Lặp: so `pa (104)` với `pb (103)` -> nối `103` sau `tail`, `tail = 103`, `pb` sang `106`, `moved += 1`.
  - Tiếp tục so `104` với `106`, `105` với `106`, `109` với `106`... Khi `pa` thành `None`, nối phần còn lại từ `pb` (`110`), cập nhật `a.tail = b.tail`, `b.head = b.tail = None`.
- **Mã giả:**
  ```text
  nếu b.head == None: trả về 0
  nếu a.head == None: gán a.head = b.head, a.tail = b.tail; đếm số node của b; xóa b; trả về moved
  pa = a.head; pb = b.head; moved = 0
  chọn node nhỏ hơn giữa pa, pb làm merged_head và tail (tăng moved nếu chọn pb)
  khi pa != None và pb != None:
      nếu pa.value <= pb.value: tail.next = pa; tail = pa; pa = pa.next
      ngược lại: tail.next = pb; tail = pb; pb = pb.next; moved += 1
  nếu pa != None: tail.next = pa; merged_tail = a.tail
  ngược lại: tail.next = pb; merged_tail = b.tail; đếm tiếp các node còn lại của pb vào moved
  a.head = merged_head; a.tail = merged_tail; a.tail.next = None
  b.head = None; b.tail = None
  trả về moved
  ```
- **Số node phải đi qua:** Mỗi node của `a` và `b` chỉ được xét đúng 1 lần $\Rightarrow n + m$ bước, độ phức tạp $O(n + m)$.

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | $O(m(n+m))$, chậm rõ rệt khi đông khách (460.37 ms tại $n=2000$) | $O(n+m)$, rất nhanh (0.66 ms tại $n=2000$; 100.000 khách mỗi quầy dưới 1 giây) |
| Bộ nhớ phụ | $O(1)$ (chỉ dùng vài biến con trỏ) | $O(1)$ (chỉ dùng vài biến con trỏ) |
| Độ dễ đọc | Dễ hiểu ngay theo tư duy chèn từng người vào hàng | Cần chú ý thao tác nối đuôi và chọn `head` ban đầu |
| Dễ bảo trì | Ngắn, ít nhánh điều kiện | Rõ ràng, tách biệt rõ 3 bước (chọn đầu, gộp giữa, nối đuôi) |
| Phù hợp ngày đông khách | Kém — hàng chờ vài nghìn khách sẽ gây khựng hệ thống | Rất phù hợp — xử lý tức thời kể cả khi cao điểm |

Phiên bản Python, máy đo: Python 3.15.2 trên Windows 64-bit (trung bình 3 lần đo bằng `timeit`).

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 500 | 25.64 | 0.09 |
| 1.000 | 112.34 | 0.32 |
| 2.000 | 460.37 | 0.66 |

Lựa chọn và lý do: Chọn **Giải pháp 2 (`merge_v2`)**. Vì cả hai giải pháp đều tốn $O(1)$ bộ nhớ phụ và giữ nguyên node cũ, nhưng Giải pháp 2 đạt độ phức tạp tuyến tính $O(n + m)$, nhanh hơn hàng trăm lần khi dữ liệu lớn (tại $n=2000$ nhanh hơn ~700 lần) và đảm bảo mượt mà khi siêu thị đông khách.
