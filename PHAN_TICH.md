# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | Tiêu chí (str: "1", "2", "3") | Danh sách suất chiếu đã sắp xếp theo đúng tiêu chí, không làm thay đổi lịch gốc | Lỗi: Tiêu chí phải là 1, 2 hoặc 3 (khi nhập ngoài 1, 2, 3, rỗng hoặc chữ) |
| 2. Đặt vé | Mã suất (str, không phân biệt hoa thường), số vé (str chuyển sang int) | Đã đặt vé suất <mã>, còn <n> ghế và cập nhật lại số ghế trống trong shows | Lỗi: Không có suất <mã> (sai mã); Lỗi: Suất <mã> đã hết vé (ghế = 0); Lỗi: Số vé phải từ 1 đến <ghế trống> (số vé <= 0, vượt ghế trống, số thực hoặc rỗng) |
| 3. Xem suất còn vé | Không cần nhập thêm | Danh sách các suất có ghế trống > 0 xếp theo tiêu chí 1 (giờ tăng, phòng tăng) | Suất vừa đặt về 0 ghế sẽ không còn xuất hiện trong danh sách |
| 4. Thoát | Chọn "4" (str) | Tạm biệt! và kết thúc chương trình | Lựa chọn ngoài 1–4 in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4. |

## 2. Luồng chương trình

1. Khởi tạo danh sách suất chiếu mẫu shows = make_shows().
2. Lặp vô hạn (while True):
   - In menu chính bằng show_menu().
   - Đọc choice = input("Chọn chức năng (1-4): ").strip().
   - Nếu choice == "1": in 3 tiêu chí phụ, đọc criterion, gọi sort_shows(shows, criterion) và in kết quả qua show_rows(). Nếu có ValueError thì in Lỗi: <thông báo>.
   - Nếu choice == "2": đọc code và seats_text, gọi book(shows, code, seats_text). Hợp lệ thì in Đã đặt vé suất <mã>, còn <n> ghế; nếu ValueError thì in Lỗi: <thông báo>.
   - Nếu choice == "3": gọi still_open(shows) và in kết quả bằng show_rows().
   - Nếu choice == "4": in Tạm biệt! và break khỏi vòng lặp.
   - Các trường hợp khác: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4..

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

- **Tiêu chí 1 (giờ tăng, cùng giờ phòng tăng):** (show[2], show[3]) → (giờ, phòng).
- **Tiêu chí 2 (ghế trống giảm, cùng ghế giờ tăng, rồi phòng tăng):** (-show[4], show[2], show[3]) → (-ghế_trống, giờ, phòng).
- **Tiêu chí 3 (tên phim A-Z, cùng phim giờ tăng):** (show[1], show[2]) → (tên_phim, giờ).

Python so sánh hai tuple theo thứ tự **từ trái sang phải** (so sánh phần tử đầu tiên trước; nếu bằng nhau mới xét phần tử thứ hai, cứ thế tiếp tục cho đến khi tìm được cặp khác nhau).

**Chạy tay tiêu chí 2 trên 6 suất mẫu:**
- S01 (19:30, P3, 42 ghế): (-42, "19:30", 3)
- S02 (09:15, P1, 120 ghế): (-120, "09:15", 1)
- S03 (09:15, P2, 42 ghế): (-42, "09:15", 2)
- S04 (21:50, P1, 0 ghế): (0, "21:50", 1)
- S05 (14:00, P2, 80 ghế): (-80, "14:00", 2)
- S06 (19:30, P1, 42 ghế): (-42, "19:30", 1)

Xếp khóa tăng dần:
(-120, "09:15", 1) < (-80, "14:00", 2) < (-42, "09:15", 2) < (-42, "19:30", 1) < (-42, "19:30", 3) < (0, "21:50", 1).

**Thứ tự kết quả:** S02, S05, S03, S06, S01, S04.

## 4. Vì sao reverse=True sai

Khi dùng khóa (ghế trống, giờ, phòng) kèm reverse=True, Python sẽ đảo chiều **toàn bộ** các thành phần trong tuple (ghế trống giảm, giờ cũng giảm, phòng cũng giảm).

Ở nhóm cùng có **42 ghế** (S03, S06, S01):
- **Kết quả sai khi dùng reverse=True:** S01 (19:30, P3) → S06 (19:30, P1) → S03 (09:15, P2). (Giờ muộn hiện trước giờ sớm, cùng giờ thì phòng 3 hiện trước phòng 1).
- **Kết quả đúng khi đổi dấu -ghế_trống:** S03 (09:15, P2) → S06 (19:30, P1) → S01 (19:30, P3).

## 5. Big-O, sorted và list.sort()

- **Big-O của sort_shows:** $O(n \log n)$ (Python dùng thuật toán Timsort). Mỗi tiêu chí chỉ gọi sorted đúng 1 lần nên với 20.000 suất chạy rất nhanh (dưới 2 giây).
- **sorted() vs list.sort():**
  - sorted(shows, key=...) trả về một **list mới** đã sắp xếp và giữ nguyên list gốc shows.
  - shows.sort(key=...) sắp xếp **trực tiếp tại chỗ** (in-place) làm thay đổi thứ tự list gốc và trả về None.