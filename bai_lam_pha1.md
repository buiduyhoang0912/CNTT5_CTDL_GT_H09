# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Bùi Duy Hoàng
- **Lớp:** CNTT5
- **Link repository:**
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** Python 3.15.2

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Duyệt tuyến tính qua tối đa n phần tử trong danh sách ds_khach_tiem. |
| loc_trung | O(n^2) | Vòng lặp duyệt n phần tử, mỗi lần kiểm tra `not in ket_qua` mất O(n) trên list. |
| goi_het | O(n^2) | Vòng lặp chạy n lần, mỗi lần gọi `ds_cho.pop(0)` phải dịch các phần tử còn lại mất O(n). |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] huy_tiem
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
VXXV
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Khi chuỗi có độ dài chẵn (hoặc rỗng), quá trình cắt `ma[1:-1]` đưa chuỗi về độ dài 0 nên không thoả điều kiện dừng `len(ma) == 1` và truy cập `ma[0]` gây lỗi `IndexError`.
