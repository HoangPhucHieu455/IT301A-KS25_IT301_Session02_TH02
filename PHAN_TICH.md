# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho sách | Không nhập thêm (sử dụng danh sách `books` kiểu `list[list]`) | Từng dòng `<STT>. <Mã> \| <Tên sách> \| tồn <Số cuốn> \| <Giá bán>đ` và dòng cuối `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Nếu kho rỗng: `Kho sách đang trống.` |
| 2. Nhập sách | - Luôn nhập `code` (`str`).<br>- Nếu mã đã có: nhập `qty_text` (`str`).<br>- Nếu mã mới: nhập `title` (`str`), `price_text` (`str`), `qty_text` (`str`). | - Mã đã có: `Mã đã có: <Tên> (tồn <cũ>).` rồi `Đã cộng thêm sách. Tồn mới: <mới>.`<br>- Mã mới: thêm vào cuối kho, in `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | Kho giữ nguyên, in:<br>- `Lỗi: Mã sách không được để trống`<br>- `Lỗi: Mã sách <MÃ> đã có trong kho` (khi gọi trực tiếp `add_book`)<br>- `Lỗi: Tên sách không được để trống`<br>- `Lỗi: Giá bán phải là số nguyên dương` (`0`, âm, thực, chữ, rỗng)<br>- `Lỗi: Số lượng phải là số nguyên dương` (`0`, âm, thực, chữ, rỗng) |
| 3. Bán sách | `code` (`str`), `qty_text` (`str`) | Trừ số tồn trong kho và in `Đã bán. <Tên sách> còn <số tồn mới> cuốn.` (bán hết đúng bằng tồn thì còn `0` cuốn) | Kho giữ nguyên, in:<br>- `Lỗi: Mã sách không được để trống`<br>- `Lỗi: Mã sách <MÃ> không có trong kho`<br>- `Lỗi: Số lượng phải là số nguyên dương`<br>- `Lỗi: Không đủ sách: còn <n> cuốn` (khi `qty > tồn`) |
| 4. Top 3 sách tồn nhiều nhất | Không nhập thêm (`k = 3` cố định từ menu) | Dòng tiêu đề `Top 3 sách tồn nhiều nhất:` và tối đa 3 dòng `<STT>. <Mã> \| <Tên> \| tồn <Số cuốn> \| <Giá>đ` (nhiều trước, bằng nhau giữ thứ tự kho; kho ít hơn 3 đầu sách thì in bấy nhiêu) | Nếu kho rỗng: `Kho sách đang trống.` |
| Menu chính (1–5) | `choice` (`str`) | Chạy chức năng 1–4 tương ứng; nhập `5` thì in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát | Nhập ngoài `1`..`5` (`x`, `7`, `2.5`, Enter rỗng...): in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```plaintext
BƯỚC 1: Khởi tạo kho sách ban đầu books = make_books() (bản sao độc lập của SAMPLE_BOOKS).
BƯỚC 2: Lặp vô hạn (while True):
    2.1. In menu chính 1..5 và đọc lựa chọn choice (strip khoảng trắng).
    2.2. Xử lý theo choice:
        - choice == "1" (Xem kho sách):
            + Nếu books rỗng -> in "Kho sách đang trống."
            + Ngược lại -> in danh sách đánh số 1..n; gọi stock_summary(books) lấy
              (số đầu sách, tổng số cuốn, tổng giá trị tồn) và in dòng tổng kết.
        - choice == "2" (Nhập sách):
            + Đọc mã sách, chuẩn hóa strip().upper(). Nếu rỗng -> báo lỗi.
            + Tìm mã bằng find_book(books, clean_code):
                * Nếu tìm thấy đầu sách: in tên và số tồn hiện tại, hỏi số lượng nhập thêm,
                  gọi add_stock(book, qty_input) trong khối try/except ValueError.
                * Nếu chưa có: hỏi tiếp tên sách, giá bán, số lượng nhập,
                  gọi add_book(books, ...) trong khối try/except ValueError để thêm vào cuối kho.
        - choice == "3" (Bán sách):
            + Hỏi mã sách và số lượng bán.
            + Gọi sell_book(books, code, qty): kiểm tra mã tồn tại, kiểm tra số lượng nguyên dương,
              kiểm tra số lượng bán <= số tồn; nếu hợp lệ trừ tồn và in số cuốn còn lại,
              nếu sai bắt ValueError và in "Lỗi: <thông báo>".
        - choice == "4" (Top 3 sách tồn nhiều nhất):
            + Nếu books rỗng -> in "Kho sách đang trống."
            + Ngược lại -> gọi top_stock(books, 3) (dùng sorted không làm đổi thứ tự books),
              in tiêu đề và từng dòng kết quả.
        - choice == "5" (Thoát):
            + In "Đã đóng sổ kho. Hẹn gặp lại!" rồi thoát vòng lặp (break).
        - Lựa chọn khác:
            + In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- **Vì sao không được sắp xếp thẳng (`books.sort(...)`) trên danh sách kho?**
  - Danh sách `books` lưu thứ tự nhập kho ban đầu của các đầu sách (mã cũ trước, sách mới nhập thêm nằm ở cuối). Nếu gọi `books.sort(...)` tại chỗ (in-place), thứ tự thực tế của kho sẽ bị xáo trộn vĩnh viễn sau một lần xem Top 3: lần xem kho tiếp theo (Chức năng 1) sẽ bị đảo lộn thứ tự, và quy tắc *"tồn bằng nhau thì giữ đúng thứ tự gốc trong kho"* cho các lần thao tác sau cũng bị sai lệch khi số tồn thay đổi rồi sắp xếp lại.
- **Bộ nhớ phụ của giải pháp đã chọn (`sorted(books, key=lambda book: -book[2])[:k]`):**
  - Hàm `sorted(books, ...)` tạo ra một danh sách mới `ranked_books` chứa `n` tham chiếu trỏ tới các phần tử con sẵn có trong `books` (không sao chép sâu nội dung từng đầu sách), ngoài ra thuật toán Timsort của Python dùng tối đa $O(n)$ bộ nhớ tạm trong quá trình trộn. Cắt lát `[:k]` (với `k = 3`) tạo danh sách kết quả kích thước tối đa `3` ($O(1)$).
  - Do đó, **độ phức tạp bộ nhớ phụ (auxiliary space) theo `n` (số đầu sách) là $O(n)$**, đồng thời danh sách `books` gốc hoàn toàn không bị thay đổi thứ tự.

## 4. Big-O

Gọi `n` là số đầu sách hiện có trong kho `books`:

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| Chức năng 1: Xem kho sách (`show_books`, `stock_summary`) | $O(n)$ | Duyệt qua toàn bộ `n` đầu sách để in từng dòng, cộng tổng số cuốn và cộng tích `số cuốn × giá bán`. |
| Chức năng 2: Nhập sách (`find_book` + `add_stock` hoặc `add_book`) | $O(n)$ | Bước tìm kiếm tuần tự `find_book` để kiểm tra mã đã có hay chưa cần duyệt tối đa `n` đầu sách; việc cộng tồn ($O(1)$) hay `append` cuối danh sách ($O(1)$ khấu hao) không làm vượt quá $O(n)$. |
| Chức năng 3: Bán sách (`sell_book`) | $O(n)$ | Phải gọi `find_book` tìm mã sách cần bán trong tối đa `n` đầu sách, sau đó kiểm tra và trừ số tồn trong $O(1)$. |
| Chức năng 4: Top 3 sách tồn nhiều nhất (`top_stock`) | $O(n \log n)$ | Sử dụng `sorted()` (thuật toán Timsort) trên `n` đầu sách tốn $O(n \log n)$ thời gian trong trường hợp xấu nhất, rồi lấy 3 phần tử đầu trong $O(1)$. |
