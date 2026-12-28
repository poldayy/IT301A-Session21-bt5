# PHÂN TÍCH LỖI TÌM KIẾM TUYẾN GHN

## 1. Chạy tay mã cũ với TD-11 (giới hạn 5 vòng)

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài trước → sau |
|---|---:|---:|---:|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | lo = 2 | 6 → 4 |
| 2 | 2 | 5 | 3 | Q3-02 | lo = 3 | 4 → 3 |
| 3 | 3 | 5 | 4 | TD-05 | lo = 4 | 3 → 2 |
| 4 | 4 | 5 | 4 | TD-05 | lo = 4 | 2 → 2 |
| 5 | 4 | 5 | 4 | TD-05 | lo = 4 | 2 → 2 |

## 2. Xác định lỗi thứ nhất

Câu hỏi soát lỗi số 3: đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng không? Không, kể từ vòng 4. Dòng `lo = mid` khiến lo không đổi khi mid == lo. Sửa thành `lo = mid + 1`.

## 3. Chỉ sửa lỗi thứ nhất, tìm AA-00

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài trước → sau |
|---|---:|---:|---:|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | hi = 2 | 6 → 3 |
| 2 | 0 | 2 | 1 | Q1-01 | hi = 1 | 3 → 2 |
| 3 | 0 | 1 | 0 | BT-02 | hi = 0 | 2 → 1 |
| 4 | 0 | 0 | 0 | BT-02 | hi = 0 | 1 → 1 |
| 5 | 0 | 0 | 0 | BT-02 | hi = 0 | 1 → 1 |

Hàm không dừng. Từ vòng 4, hi = mid không làm đoạn ngắn đi. Sửa thành `hi = mid - 1`.

## 4. Vì sao ba tuyến đầu không treo?

- Q1-07: mid = 2 ngay vòng đầu, trả 2.
- BT-02: các mid lần lượt là 2, 1, 0; trả 0.
- Q1-01: các mid lần lượt là 2, 1; trả 1.

Cả ba đều tìm thấy trước khi gặp trạng thái biên không đổi.

## 5. Chứng minh hàm luôn dừng

Gọi L = hi - lo + 1 là độ dài đoạn đang xét. Khi chưa tìm thấy, nếu cập nhật lo = mid + 1 thì độ dài mới là hi - mid, giảm mid - lo + 1 >= 1. Nếu cập nhật hi = mid - 1 thì độ dài mới là mid - lo, giảm hi - mid + 1 >= 1. Vì độ dài ban đầu hữu hạn và giảm ít nhất 1 mỗi vòng, cuối cùng hàm tìm thấy mã hoặc đoạn rỗng (lo > hi) và trả None.

## 6. Số vòng tối đa với 500 tuyến

Mỗi vòng chưa tìm thấy giữ lại tối đa một nửa số phần tử (làm tròn xuống). Độ dài lớn nhất trước các vòng lần lượt là 500, 250, 125, 62, 31, 15, 7, 3, 1. Sau vòng 9, hàm đã tìm thấy hoặc đoạn rỗng. Vậy tối đa 9 vòng, tương đương floor(log2(500)) + 1.

## 7. Độ phức tạp

- Thời gian tốt nhất: O(1).
- Thời gian xấu nhất: O(log n), với giả định so sánh mã tuyến có chi phí hằng số.
- Bộ nhớ phụ: O(1), chỉ dùng lo, hi, mid và không tạo list phụ.

## 8. Sáu nhóm dữ liệu kiểm thử

Gọi R = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"].

| Nhóm | List | Mã tìm | Mong đợi | Thực tế |
|---|---|---|---|---|
| 1. Rỗng | [] | Q1-01 | None | None |
| 2. Một tuyến | ["Q1-01"] | AA-00 | None | None |
| 2. Một tuyến | ["Q1-01"] | TD-11 | None | None |
| 3. Hai tuyến | ["BT-02", "Q1-01"] | BT-02 | 0 | 0 |
| 3. Hai tuyến | ["BT-02", "Q1-01"] | Q1-01 | 1 | 1 |
| 4. Tuyến đầu | R | BT-02 | 0 | 0 |
| 5. Tuyến cuối | R | TD-11 | 5 | 5 |
| 6. Không có | R | Q2-04 | None | None |

Đã chạy thực tế cả 8 trường hợp trên bằng Python, tất cả đều khớp kết quả mong đợi. Kịch bản chính cũng in đúng cả 6 dòng. Chưa có 4 test gốc của đề nên chưa xác nhận kết quả pytest của bộ test gốc.
