PHÂN TÍCH BÀI TẬP FAHASA STOCK CLI

1. Phân tích Input và Output

Chức năng 1: Xem kho sách

Input: Danh sách sách hiện có trong kho.

Output: Hiển thị mã sách, tên sách, số lượng tồn, giá bán của từng đầu sách. Sau đó hiển thị tổng số đầu sách, tổng số cuốn và tổng giá trị tồn kho.

Chức năng 2: Nhập sách

Input: Mã sách, tên sách, giá bán và số lượng nhập.

Output: Nếu mã sách đã tồn tại thì cộng số lượng nhập vào số lượng cũ. Nếu mã sách chưa tồn tại thì thêm đầu sách mới vào cuối danh sách.

Trường hợp dữ liệu không hợp lệ, chương trình thông báo lỗi và không làm thay đổi kho sách.

Chức năng 3: Bán sách

Input: Mã sách và số lượng cần bán.

Output: Nếu mã sách tồn tại và số lượng bán hợp lệ thì trừ số lượng tồn và thông báo số sách còn lại.

Nếu mã sách không tồn tại, số lượng không hợp lệ hoặc số lượng bán lớn hơn số lượng tồn thì thông báo lỗi. Kho sách không bị thay đổi khi thao tác thất bại.

Chức năng 4: Top 3 sách tồn nhiều nhất

Input: Danh sách sách trong kho.

Output: Hiển thị ba đầu sách có số lượng tồn lớn nhất. Nếu số lượng tồn bằng nhau thì giữ thứ tự ban đầu trong kho.

Chức năng 5: Thoát

Input: Người dùng chọn số 5.

Output: In thông báo "Đã đóng sổ kho. Hẹn gặp lại!" và kết thúc chương trình.

2. Các trường hợp dữ liệu sai

Số lượng và giá bán phải là số nguyên dương. Các giá trị như 0, số âm, số thập phân, chữ hoặc bỏ trống đều không hợp lệ.

Khi nhập mã sách trống, mã sách đã tồn tại hoặc tên sách trống, chương trình phải thông báo lỗi tương ứng.

Khi bán sách không có trong kho, chương trình thông báo mã sách không tồn tại.

Khi bán số lượng lớn hơn số lượng tồn, chương trình thông báo số sách còn lại và không thay đổi số lượng trong kho.

Khi nhập lựa chọn menu không hợp lệ, chương trình thông báo lỗi và hiển thị lại menu.

3. Luồng hoạt động của chương trình

Bước 1: Khởi tạo danh sách sách từ dữ liệu mẫu bằng hàm make_books().

Bước 2: Hiển thị menu gồm năm chức năng.

Bước 3: Nhận lựa chọn của người dùng.

Bước 4: Nếu chọn xem kho thì gọi hàm stock_summary() để tính tổng số đầu sách, số cuốn và giá trị tồn kho.

Bước 5: Nếu chọn nhập sách thì kiểm tra mã sách. Nếu đã có thì gọi add_stock(), nếu chưa có thì gọi add_book(). 
 
Bước 6: Nếu chọn bán sách thì gọi sell_ book() để kiểm tra mã sách, số lượng bán và cập nhật số lượng tồn.
 
Bước 7: Nếu chọn Top 3 thì gọi top_stoc k() để lấy ba đầu sách tồn nhiều nhất.
 
Bước 8: Nếu chọn thoát thì in thông báo và kết thúc chương trình.

Nếu lựa chọn không hợp lệ, chương trình thông báo lỗi và quay lại menu chính.

4. Giải thích cách xử lý Top 3

Không nên sắp xếp trực tiếp danh sách kho vì việc đó sẽ làm thay đổi thứ tự ban đầu của các đầu sách.

Chương trình sử dụng hàm sorted() để tạo một danh sách mới được sắp xếp theo số lượng tồn giảm dần.

Cách này giữ nguyên danh sách kho ban đầu. Khi hai đầu sách có số lượng tồn bằng nhau, sorted() giữ thứ tự xuất hiện ban đầu.

Bộ nhớ phụ cần thiết là O(n), trong đó n là số đầu sách trong kho.

5. Phân tích độ phức tạp Big-O

Chức năng 1: Xem kho sách

Duyệt qua toàn bộ danh sách để tính tổng số cuốn và tổng giá trị tồn kho.

Độ phức tạp thời gian: O(n).

Chức năng 2: Nhập sách

Tìm mã sách trong danh sách để kiểm tra trùng lặp. Trường hợp xấu nhất phải duyệt toàn bộ danh sách.

Độ phức tạp thời gian: O(n).

Chức năng 3: Bán sách

Tìm đầu sách theo mã bằng cách duyệt tuần tự danh sách.

Độ phức tạp thời gian: O(n).

Chức năng 4: Top 3 sách tồn nhiều nhất

Sử dụng sorted() để sắp xếp danh sách theo số lượng tồn giảm dần.

Độ phức tạp thời gian: O(n log n).

KẾT LUẬN

Chương trình giúp quản lý kho sách bằng danh sách trong Python. Các chức năng nhập sách, bán sách, xem tồn kho và tìm Top 3 giúp nhân viên theo dõi số lượng sách chính xác và hạn chế sai sót trong quá trình quản lý.