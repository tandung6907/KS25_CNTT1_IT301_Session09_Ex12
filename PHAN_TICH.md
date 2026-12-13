# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit`: số nguyên dương | Tạo lịch sử rỗng; sai kiểu hoặc `limit < 1` thì báo `ValueError("Giới hạn phải là số nguyên dương")` | Từ chối `0`, số âm, số thực và chuỗi |
| `view(product)` | `product`: chuỗi mã sản phẩm | Không trả về; chuẩn hóa bằng `strip().upper()` rồi đưa lên đầu | Mã rỗng bị bỏ qua; mã đã có được chuyển lên đầu, không trùng; giới hạn 1 vẫn chỉ giữ mã vừa xem |
| `items()` | Không có | Trả về list mã, mới nhất trước | Chỉ trả các mã trong giới hạn hiện tại |
| `set_limit(limit)` | Số nguyên dương | Không trả về; đổi giới hạn | Giảm giới hạn giữ mã mới nhất; giới hạn sai báo lỗi và không đổi danh sách |
| `clear()` | Không có | Không trả về; xóa lịch sử | Xem tiếp sẽ bắt đầu lại với giới hạn hiện tại |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

Mới nhất ở đầu trái deque. `appendleft()` thêm vào trái; khi đầy, `maxlen` tự bỏ đầu phải, tức sản phẩm cũ nhất.

## 3. Các bước của view; chạy tay

| Lượt xem | Danh sách sau lượt |
|---|---|
| `SP01` | `['SP01']` |
| `sp02` | `['SP02', 'SP01']` |
| `' SP03 '` | `['SP03', 'SP02', 'SP01']` |
| `SP04` | `['SP04', 'SP03', 'SP02']` |
| `SP02` (đã có) | Xóa `SP02` ở vị trí cũ, đưa lên đầu: `['SP02', 'SP04', 'SP03']` |

## 4. set_limit

`deque.maxlen` không đổi được sau khi tạo. Vì vậy kiểm tra giới hạn trước, rồi tạo deque mới với `maxlen` mới, chỉ sao chép tối đa `limit` phần tử đầu (mới nhất). Cách này giữ đúng sản phẩm mới khi giảm giới hạn; khi tăng, các phần tử hiện có đều được sao chép.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Xem `A, B, C, D`, giới hạn 3 | `['D', 'C', 'B']` | `['D', 'C', 'B']` |
| Xem `A, B, C, A`, giới hạn 3 | `['A', 'C', 'B']` | `['A', 'C', 'B']` |
| Xem `sp01, ' SP01 ', '   ', ''` | `['SP01']` | `['SP01']` |
| Xem `A, B`, giới hạn 1 | `['B']` | `['B']` |
| `ABCD`, giảm 4 xuống 2, tăng lên 3 rồi xem `E, F` | `['F', 'E', 'D']` | `['F', 'E', 'D']` |
| Tạo hoặc đổi giới hạn thành `0`, `-1`, `2.5`, `'3'` | Báo `ValueError`; danh sách không đổi | Đạt; danh sách không đổi |
| Xóa lịch sử rồi xem `B` | `['B']` | `['B']` |
| 200.000 lượt xem, giới hạn 20 | `['SP49', 'SP48']` ở hai vị trí đầu | `['SP49', 'SP48']` |

## 6. Độ phức tạp

`deque.remove()` cần tối đa N so sánh và xóa, nên `view` là O(N); thêm đầu là O(1). `items()` tạo list nên O(N). `set_limit()` sao chép tối đa N mã nên O(N). Kiểm tra mã có sẵn trên deque tốn O(N); 200.000 lượt xem dùng giới hạn 20 để kiểm tra hiệu năng với N nhỏ, phù hợp giới hạn lịch sử sản phẩm.

Nếu dùng list và `insert(0, ...)`, mỗi lượt thêm phải dời tối đa N phần tử nên O(N); `pop(0)` cũng phải dời phần tử. Deque thêm/xóa ở hai đầu O(1), phù hợp thao tác này; chỉ tìm và xóa mã trùng còn O(N).
