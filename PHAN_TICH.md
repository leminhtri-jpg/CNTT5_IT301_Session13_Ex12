# Bài 12 – Giới hạn lượt dùng mã khuyến mãi Tết của Xanh SM

> Bản tham khảo do AI hỗ trợ. Số đo và kết quả dưới đây được ghi nhận khi kiểm thử bản tham khảo. Đề yêu cầu sinh viên tự làm theo mức AI-0.

## 1. Input / Output

`PromoBook` lưu số lượt còn lại của mỗi mã và các cặp khách với mã đã áp dụng thành công. Mọi mã khách và mã khuyến mãi được chuẩn hóa bằng `normalize` trước khi tra cứu hoặc lưu.

| Hàm / phương thức | Đầu vào | Trả về khi hợp lệ | Trường hợp đặc biệt |
|---|---|---|---|
| `normalize(text)` | `text: str` | Chuỗi đã bỏ khoảng trắng hai đầu và viết hoa, ví dụ `" kh001 "` thành `"KH001"`. | Chỉ có khoảng trắng thì kết quả là `""`. Đề không quy định thêm thông báo từ chối mã rỗng. |
| `PromoBook()` | Không có đối số | Tạo một sổ mới. `__init__` khởi tạo một dict và một set rỗng, tự trả `None`. | Mỗi sổ có dữ liệu độc lập. |
| `add_code(code, max_uses)` | `code: str`, `max_uses: int` | Trả `str`, ví dụ `Đã thêm mã XANH50 (2 lượt)`. Lưu hạn mức ban đầu. | Trùng mã trả `Mã đã tồn tại: XANH50`. Hạn mức 0 trả `Số lượt không hợp lệ: 0`. Cả hai trường hợp đều giữ nguyên dữ liệu. |
| `use(customer, code)` | `customer: str`, `code: str` | Trả `str`, ví dụ `Áp dụng XANH50 cho KH001 (còn 1 lượt)`. Giảm số lượt đi 1 và thêm cặp đã dùng. | Trả lần lượt theo điều kiện đầu tiên đúng trong ba lỗi `Mã không tồn tại: TET2026`, `KH001 đã dùng mã XANH50`, `Mã XANH50 đã hết lượt`. Không cập nhật dữ liệu khi bị từ chối. |
| `remaining(code)` | `code: str` | Trả `int` là số lượt hiện có, kể cả `0` khi đã hết. | Trả `-1` nếu mã chưa được thêm. Tra cứu không tạo mã mới. |

Bản tham khảo nhận hạn mức là số nguyên dương. Nếu mã vừa trùng vừa có hạn mức sai, hàm ưu tiên báo trùng. Đề không quy định riêng thứ tự của hai lỗi này trong `add_code`.

Một khách được dùng các mã khác nhau. Khi có 100.000 yêu cầu, từng lần gọi `use` vẫn trả một thông báo như trên. Có thể đếm các lý do từ những thông báo đã trả mà không sửa sổ khi từ chối.

## 2. Chạy tay các lệnh `use`

Ba lệnh thêm mã ở đầu kịch bản chỉ tạo được `XANH50` với 2 lượt. Lệnh thứ hai trùng mã và `SANBAY` có hạn mức bằng 0 nên đều bị từ chối.

Tệp khởi đầu có **5** lần gọi `use`. Bảng giữ nguyên 5 lệnh đó và thêm dòng 6 riêng để đối chiếu trường hợp vừa dùng trùng vừa hết lượt. Lệnh bổ sung không nằm trong đoạn in kết quả mẫu.

Đặt `P1 = ("KH001", "XANH50")` và `P2 = ("KH002", "XANH50")`. Cột tập chỉ ghi các cặp đã áp dụng thành công. Thứ tự phần tử trong set không ảnh hưởng đến kết quả.

| Bước | Lệnh | Lượt XANH50 còn lại | Tập đã dùng | Thông báo |
|---:|---|---:|---|---|
| 1 | `use("KH001", "XANH50")` | 1 | `{P1}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| 2 | `use("kh001", " xanh50")` | 1 | `{P1}` | `KH001 đã dùng mã XANH50` |
| 3 | `use("KH002", "XANH50")` | 0 | `{P1, P2}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| 4 | `use("KH003", "XANH50")` | 0 | `{P1, P2}` | `Mã XANH50 đã hết lượt` |
| 5 | `use("KH003", "TET2026")` | 0 | `{P1, P2}` | `Mã không tồn tại: TET2026` |
| 6 (bổ sung) | `use("KH001", "XANH50")` | 0 | `{P1, P2}` | `KH001 đã dùng mã XANH50` |

Kết thúc kịch bản, `remaining("XANH50")` trả `0`, còn `remaining("TET2026")` trả `-1`. Mã đầu tiên đã hết lượt, mã thứ hai chưa tồn tại.

## 3. Thiết kế dữ liệu và khóa tuple

| Câu hỏi cần trả lời | Cấu trúc | Ví dụ sau hai lần thành công |
|---|---|---|
| Mã còn mấy lượt? | `self._remaining` là dict ánh xạ mã đã chuẩn hóa tới số lượt còn lại. | `{"XANH50": 0}` |
| Khách đã dùng mã này chưa? | `self._used` là set các tuple `(customer, code)` đã chuẩn hóa. | `{("KH001", "XANH50"), ("KH002", "XANH50")}` |

Cả hai phép tra cứu có thời gian trung bình O(1) khi độ dài mã được giới hạn. Một tuple gồm hai chuỗi là đối tượng băm được, phù hợp để làm phần tử của set. List có thể bị sửa và không băm được. Nếu chỉ lưu mã khách, hệ thống sẽ chặn nhầm khách khi họ muốn dùng mã khác. Nếu chỉ lưu mã khuyến mãi, khách sau sẽ bị chặn ngay khi khách đầu đã dùng.

Sau mỗi yêu cầu, lấy hạn mức ban đầu trừ số cặp đã dùng của riêng mã đó phải thu được số lượt còn lại. Với `XANH50` ở bước 3, phép kiểm tra cho `2 - 2 = 0`. Chỉ cần một lần trừ thiếu hoặc ghi nhận thiếu là hai con số sẽ lệch nhau.

## 4. Thứ tự kiểm tra

Sau khi chuẩn hóa cả hai chuỗi, `use` thực hiện theo thứ tự sau.

1. Tra mã trong dict. Nếu chưa có mã thì trả lỗi mã không tồn tại. Dùng `left is None` để phân biệt với số lượt bằng 0.
2. Kiểm tra tuple khách và mã trong set. Nếu đã có cặp này, trả lỗi khách đã dùng.
3. Nếu số lượt bằng 0, trả lỗi hết lượt.
4. Chỉ khi qua ba bước trên mới giảm số lượt đi 1, thêm tuple vào set và trả kết quả thành công.

Ví dụ, thêm mã `A` với 1 lượt và cho `KH1` dùng thành công. Khi `KH1` dùng lại, cả hai điều kiện đều đúng. Kiểm tra khách trước cho `KH1 đã dùng mã A` theo yêu cầu. Nếu kiểm tra số lượt trước, kết quả lại là `Mã A đã hết lượt`. Cả hai cách cùng từ chối nhưng sẽ phân loại yêu cầu vào hai lý do khác nhau.

## 5. Chi phí nếu dùng list

Giả sử mỗi mã giữ một list khách theo thứ tự dùng thành công. Mỗi yêu cầu tìm khách từ đầu list trước khi kiểm tra hết lượt. Với dữ liệu đúng như `test_100000_luot`, khách thứ i có mã tạo từ `i % 80000`, bắt đầu ở i = 0.

| Nhóm yêu cầu | Số phép so sánh mã khách | Kết quả |
|---|---:|---:|
| 60.000 khách đầu đều mới, list tăng từ 0 lên 60.000 phần tử | 0 + 1 + … + 59.999 | 1.799.970.000 |
| 20.000 khách mới tiếp theo không có trong list, mã đã hết lượt | 20.000 × 60.000 | 1.200.000.000 |
| 20.000 yêu cầu cuối lặp lại nhóm 20.000 khách đầu tiên | 1 + 2 + … + 20.000 | 200.010.000 |
| **Tổng** | | **3.199.980.000** |

Như vậy cần khoảng **3,2 tỷ phép so sánh** nếu dùng list theo đúng thứ tự trên. Đây là phép tính tay. Số lần so sánh thay đổi nếu thứ tự yêu cầu thay đổi. Dùng set giúp kiểm tra thành viên trong thời gian trung bình O(1) cho mỗi yêu cầu với mã dài cố định.

## 6. Bộ dữ liệu thử

### 6.1. Ba khách dùng một mã hai lượt

Tạo sổ mới và chạy các lệnh dưới đây từ thư mục chứa `luot_dung_ma.py`. Có thể thử riêng trong trình thông dịch Python để giữ nguyên đầu ra mẫu.

```python
from luot_dung_ma import PromoBook

book = PromoBook()
print(book.add_code("TET25", 2))
print(book.use("KH01", "TET25"))
print(book.use(" kh01 ", "tet25"))
print(book.use("KH02", "TET25"))
print(book.use("KH03", "TET25"))
print(book.use("KH01", "TET25"))
```

| Bước | Dự đoán trước khi chạy | Kết quả chạy thật | Còn lại |
|---:|---|---|---:|
| 1 | `Đã thêm mã TET25 (2 lượt)` | `Đã thêm mã TET25 (2 lượt)` | 2 |
| 2 | `Áp dụng TET25 cho KH01 (còn 1 lượt)` | `Áp dụng TET25 cho KH01 (còn 1 lượt)` | 1 |
| 3 | `KH01 đã dùng mã TET25` | `KH01 đã dùng mã TET25` | 1 |
| 4 | `Áp dụng TET25 cho KH02 (còn 0 lượt)` | `Áp dụng TET25 cho KH02 (còn 0 lượt)` | 0 |
| 5 | `Mã TET25 đã hết lượt` | `Mã TET25 đã hết lượt` | 0 |
| 6 | `KH01 đã dùng mã TET25` | `KH01 đã dùng mã TET25` | 0 |

Lượt lặp ở bước 3 vẫn để lại một lượt cho KH02. Ở bước 5, KH03 bị từ chối và không được thêm vào set. Ở bước 6, KH01 nhận đúng lý do đã dùng mã.

### 6.2. Kiểm tra độc lập

Mỗi dòng khởi tạo một sổ riêng. `A=2` nghĩa là đã gọi `add_code("A", 2)`. Nếu có bước dùng trước, bước đó đã thành công. Cột cuối ghi số lượt sau lệnh đang kiểm tra.

| Bẫy | Trạng thái trước và lệnh cần thử | Mong đợi | Chạy thật | Còn lại |
|---|---|---|---|---:|
| 3 | `add_code(" xanh50 ", 2)` | `Đã thêm mã XANH50 (2 lượt)` | `Đã thêm mã XANH50 (2 lượt)` | 2 |
| 4 | XANH50=2 → `add_code("xanh50 ", 9)` | `Mã đã tồn tại: XANH50` | `Mã đã tồn tại: XANH50` | 2 |
| 4 | `add_code("SANBAY", 0)` | `Số lượt không hợp lệ: 0` | `Số lượt không hợp lệ: 0` | -1 |
| 4 | `add_code("A", -2)` | `Số lượt không hợp lệ: -2` | `Số lượt không hợp lệ: -2` | -1 |
| 3 | XANH50=2 → `use(" kh001 ", " xanh50 ")` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` | 1 |
| 1, 3 | A=2, K1 đã dùng A → `use(" k1 ", " a ")` | `K1 đã dùng mã A` | `K1 đã dùng mã A` | 1 |
| 1 | A=1, B=2, K1 đã dùng A → `use("K1", "B")` | `Áp dụng B cho K1 (còn 1 lượt)` | `Áp dụng B cho K1 (còn 1 lượt)` | 1 |
| 2 | A=1, K1 đã dùng A → `use("K2", "A")` | `Mã A đã hết lượt` | `Mã A đã hết lượt` | 0 |
| 1, 2 | A=1, K1 đã dùng A → `use("K1", "A")` | `K1 đã dùng mã A` | `K1 đã dùng mã A` | 0 |
| 3 | `use("K1", " tet2026 ")` | `Mã không tồn tại: TET2026` | `Mã không tồn tại: TET2026` | -1 |
| 3 | A=3 → `remaining(" a ")` | `3` | `3` | 3 |
| Mã thiếu | `remaining("CHUA_CO")` | `-1` | `-1` | -1 |
| 5 | `TET=60000`, 100.000 yêu cầu từ 80.000 khách theo bộ test | 60.000 lần thành công, 20.000 lần hết lượt, 20.000 lần đã dùng, dưới 2 giây | 60.000 lần thành công, 20.000 lần hết lượt, 20.000 lần đã dùng trong 0,102 giây | 0 |

Lần đo riêng trên Linux, CPython 3.12.16, dùng `perf_counter` từ lúc tạo sổ đến khi thu đủ 100.000 thông báo. Thời gian có thể thay đổi tùy máy. Yêu cầu cuối trả `KH019999 đã dùng mã TET`. Tập đã dùng có 60.000 cặp. Các lệnh bị từ chối trong các thử nghiệm nhỏ đều giữ nguyên nội dung dict và set.

### 6.3. Đối chiếu với bộ test gốc

`python luot_dung_ma.py` in đúng 9 dòng của đề. `pytest -q` cho kết quả 6/6 test đạt. Các phép thử bổ sung ở trên được chạy riêng và không làm thay đổi tệp kiểm thử gốc.

## 7. Độ phức tạp

Gọi m là số mã đã tạo, u là số cặp khách và mã đã dùng thành công, c là độ dài mã khuyến mãi, h là độ dài mã khách. Giả sử số lượt nằm trong giới hạn số nguyên thông dụng. Tính riêng phần dữ liệu lưu lâu dài và phần bộ nhớ tạm của mỗi lần gọi.

| Hàm | Thời gian trung bình | Bộ nhớ tạm | Lý do |
|---|---|---|---|
| `normalize(text)` với độ dài L | O(L) | O(L) | Cắt khoảng trắng hai đầu và tạo chuỗi viết hoa. |
| `PromoBook.__init__` | O(1) | O(1) | Tạo dict và set rỗng. |
| `add_code` | O(c) | O(c) | Chuẩn hóa, băm mã và tạo thông báo. Thêm một khóa mới khi hợp lệ. |
| `use` | O(c + h) | O(c + h) | Xử lý hai chuỗi, tra dict và set, tạo thông báo. Chỉ thêm một cặp khi thành công. |
| `remaining` | O(c) | O(c) | Chuẩn hóa rồi tra mã một lần. |

Nếu độ dài mã được giới hạn như trong bài, cả ba phương thức nghiệp vụ mất **O(1) trung bình** theo m và u. Thao tác thêm vào bảng băm được tính bình quân qua các lần mở rộng. Khi có nhiều va chạm, thời gian một lần tra có thể tăng theo số phần tử.

Sổ cần **O(m + u)** bộ nhớ lưu trữ nếu mã có độ dài giới hạn. Với q yêu cầu, thời gian xử lý trung bình là **O(q)**. Nếu bên gọi giữ toàn bộ thông báo trong một list như bộ test hiệu năng, list này cần thêm O(q) bộ nhớ.
