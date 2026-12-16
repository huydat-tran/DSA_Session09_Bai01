# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: ...............................  Mã sinh viên: ...............

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` | Hai node trùng mã liên tiếp; xóa node cuối; xóa toàn bộ node | `test_em_remove_consecutive`, `test_em_remove_tail`, `test_em_remove_all` | Đỏ: bỏ qua node trùng liên tiếp; không cập nhật `tail` khi xóa node cuối | Sửa | `prev = prev.next` vẫn chạy sau khi xóa, khiến bỏ qua node kế tiếp. Cần chỉ di chuyển `prev` khi không xóa. Đồng thời cập nhật `tail = prev` khi xóa node cuối. | Xanh |
| `count_with_prefix` | Bảng rỗng; không có mã phù hợp; tất cả mã đều phù hợp | `test_em_count_empty` | Xanh: trả về 0 khi bảng rỗng | Giữ | Không phát hiện lỗi. Hàm duyệt từng node và kiểm tra bằng `startswith()`, không làm thay đổi bảng tin. | Xanh |
| `oldest` | Bảng rỗng; bảng có một node | `test_em_oldest_empty` | Đỏ: `AttributeError` khi truy cập `board.tail.value` vì `tail` là `None` | Sửa | Thiếu kiểm tra bảng rỗng. Thêm `if board.tail is None: return None` trước khi truy cập `tail.value`. | Xanh |

**Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`:** ...............................

**Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai?**

Vì các test có sẵn chưa bao phủ đầy đủ những trường hợp biên như hai node trùng mã liên tiếp, xóa node cuối và bảng tin rỗng. Do đó, code vẫn có lỗi dù vượt qua toàn bộ test ban đầu.

**Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:**

- **Câu lệnh:** Phân tích ba hàm `remove_all`, `count_with_prefix`, `oldest` trong file `ai_bang_tin.py`. Tìm lỗi ở các trường hợp biên, đề xuất test pytest để kiểm tra và hướng dẫn cách sửa.

- **Chỗ không đồng ý và bằng chứng:** Không mặc định kết quả AI phân tích là chính xác.Các test `test_em_remove_consecutive`, `test_em_remove_tail`, `test_em_oldest_empty` giúp xác nhận lỗi thực tế của code AI. Test `test_em_count_empty` xác nhận hàm đếm tiền tố hoạt động đúng với bảng rỗng.