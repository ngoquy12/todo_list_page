# [Bài tập] Ứng Dụng Quản Lý Công Việc (Todo List)

## 1. Mục tiêu

Sau khi hoàn thành bài tập này, học viên sẽ có khả năng:

- Nắm vững cách sử dụng DOM (Document Object Model) để thao tác với các phần tử HTML
- Hiểu và áp dụng các sự kiện (Events) trong JavaScript như `click`, `keypress`, `change`
- Thực hành quản lý dữ liệu bằng mảng (Array) trong JavaScript
- Xây dựng giao diện người dùng tương tác với HTML, CSS và JavaScript
- Tạo các chức năng CRUD (Create, Read, Update, Delete) cơ bản
- Áp dụng kỹ thuật render động (Dynamic Rendering) để cập nhật giao diện
- Xử lý validation và tương tác người dùng

## 2. Mô tả

### 2.1. Yêu cầu chung

Xây dựng một ứng dụng quản lý công việc (Todo List) với giao diện đẹp mắt, hiện đại và đầy đủ các chức năng quản lý công việc cơ bản.

### 2.2. Yêu cầu về giao diện

**Bố cục tổng thể:**
- Giao diện được căn giữa màn hình
- Sử dụng màu sắc sáng, hài hòa (không dùng gradient)
- Thiết kế responsive, thân thiện với người dùng

**Cấu trúc giao diện gồm 3 phần:**

#### a) Header (Phần đầu)
- Tiêu đề ứng dụng: "Quản Lý Công Việc"
- Input nhập liệu để thêm công việc mới
- Nút "Thêm" để thêm công việc vào danh sách

#### b) Body (Phần thân - Danh sách công việc)
- Hiển thị danh sách các công việc
- Mỗi công việc bao gồm:
  - **Checkbox**: Đánh dấu hoàn thành/chưa hoàn thành
  - **Tên công việc**: Hiển thị nội dung công việc
    - Nếu công việc đã hoàn thành → tên công việc bị gạch ngang
    - Nếu chưa hoàn thành → hiển thị bình thường
  - **Nút Sửa**: Cho phép chỉnh sửa tên công việc
  - **Nút Xóa**: Xóa công việc khỏi danh sách
- Hiển thị thông báo khi chưa có công việc nào

#### c) Footer (Phần chân)
- Đếm và hiển thị số lượng công việc đã hoàn thành / tổng số công việc
- Hiển thị badge "Hoàn thành tất cả" với icon check màu xanh khi tất cả công việc đã hoàn thành

### 2.3. Yêu cầu về chức năng

#### Chức năng 1: Thêm công việc mới
- Người dùng nhập tên công việc vào ô input
- Click nút "Thêm" hoặc nhấn phím **Enter** để thêm công việc
- Validate: Không cho phép thêm công việc rỗng (hiển thị thông báo lỗi)
- Sau khi thêm thành công:
  - Xóa nội dung trong ô input
  - Tự động focus vào ô input để tiếp tục nhập
  - Cập nhật danh sách công việc

#### Chức năng 2: Hiển thị danh sách công việc
- Render danh sách công việc từ mảng dữ liệu
- Mỗi công việc hiển thị đầy đủ: checkbox, tên, nút sửa, nút xóa
- Áp dụng style khác nhau cho công việc đã hoàn thành và chưa hoàn thành

#### Chức năng 3: Đánh dấu hoàn thành
- Click vào checkbox để đánh dấu công việc đã hoàn thành hoặc chưa hoàn thành
- Khi đánh dấu hoàn thành:
  - Tên công việc bị gạch ngang
  - Cập nhật trạng thái trong mảng dữ liệu
  - Cập nhật số đếm ở footer

#### Chức năng 4: Sửa công việc
- Click nút "Sửa" để chuyển sang chế độ chỉnh sửa
- Hiển thị ô input với nội dung hiện tại của công việc
- Hiển thị 2 nút: "Lưu" và "Hủy"
- Cho phép nhấn **Enter** để lưu, **Escape** để hủy
- Validate: Không cho phép lưu nội dung rỗng
- Sau khi lưu: Cập nhật tên công việc trong mảng và render lại

#### Chức năng 5: Xóa công việc
- Click nút "Xóa" để xóa công việc
- Hiển thị hộp thoại xác nhận trước khi xóa
- Sau khi xác nhận: Xóa công việc khỏi mảng và render lại danh sách

#### Chức năng 6: Cập nhật Footer
- Tự động đếm và hiển thị số công việc đã hoàn thành / tổng số công việc
- Khi tất cả công việc đã hoàn thành:
  - Hiển thị badge "Hoàn thành tất cả" với icon check màu xanh
  - Áp dụng animation khi badge xuất hiện

### 2.4. Yêu cầu kỹ thuật

#### HTML
- Cấu trúc HTML semantic, rõ ràng
- Sử dụng các thuộc tính `id` và `class` hợp lý
- Liên kết đúng file CSS và JavaScript

#### CSS
- Sử dụng màu sắc sáng, tương thích (không dùng gradient)
- Áp dụng hiệu ứng hover cho các nút
- Áp dụng animation cho các hành động (thêm, xóa, hoàn thành)
- Thiết kế responsive cho màn hình nhỏ

#### JavaScript
- **Quản lý dữ liệu**: Sử dụng mảng để lưu trữ danh sách công việc
- **Cấu trúc dữ liệu**: Mỗi công việc là một object gồm:
  ```javascript
  {
    id: number,        // ID duy nhất
    text: string,      // Nội dung công việc
    completed: boolean // Trạng thái hoàn thành
  }
  ```
- **DOM Manipulation**: 
  - Sử dụng `getElementById`, `querySelector` để lấy phần tử
  - Sử dụng `createElement`, `appendChild` để tạo và thêm phần tử
  - Sử dụng `innerHTML` để cập nhật nội dung
- **Event Handling**:
  - Sử dụng `addEventListener` để gắn sự kiện
  - Xử lý các sự kiện: `click`, `keypress`, `change`
- **Functions**: Tách biệt các chức năng thành các hàm riêng:
  - `init()`: Khởi tạo ứng dụng
  - `addTask()`: Thêm công việc
  - `renderTasks()`: Render danh sách công việc
  - `toggleTask()`: Đánh dấu hoàn thành
  - `editTask()`: Sửa công việc
  - `deleteTask()`: Xóa công việc
  - `updateFooter()`: Cập nhật footer

### 2.5. Gợi ý thực hiện

1. **Bước 1**: Tạo cấu trúc HTML cơ bản với header, body, footer
2. **Bước 2**: Viết CSS để tạo giao diện đẹp, căn giữa màn hình
3. **Bước 3**: Khởi tạo mảng dữ liệu và các biến DOM trong JavaScript
4. **Bước 4**: Viết hàm render để hiển thị danh sách công việc
5. **Bước 5**: Viết chức năng thêm công việc mới
6. **Bước 6**: Viết chức năng đánh dấu hoàn thành
7. **Bước 7**: Viết chức năng sửa công việc
8. **Bước 8**: Viết chức năng xóa công việc
9. **Bước 9**: Viết hàm cập nhật footer và hiển thị badge hoàn thành
10. **Bước 10**: Test tất cả các chức năng và hoàn thiện giao diện

### 2.6. Bonus (Không bắt buộc)

- Lưu dữ liệu vào `localStorage` để giữ lại khi refresh trang
- Thêm chức năng lọc công việc (Tất cả / Đã hoàn thành / Chưa hoàn thành)
- Thêm chức năng xóa tất cả công việc đã hoàn thành
- Thêm chức năng sắp xếp công việc
- Thêm âm thanh khi hoàn thành công việc

## 3. Đánh giá

Để hoàn thành bài thực hành, học viên cần:

### 3.1. Tiêu chí đánh giá

**Giao diện (30 điểm)**
- Giao diện căn giữa màn hình, đẹp mắt (10 điểm)
- Sử dụng màu sắc hài hòa, tương thích (10 điểm)
- Responsive, hiển thị tốt trên các thiết bị (10 điểm)

**Chức năng (50 điểm)**
- Thêm công việc mới (10 điểm)
- Hiển thị danh sách công việc (10 điểm)
- Đánh dấu hoàn thành (10 điểm)
- Sửa công việc (10 điểm)
- Xóa công việc (10 điểm)

**Kỹ thuật (20 điểm)**
- Sử dụng DOM manipulation đúng cách (10 điểm)
- Quản lý dữ liệu bằng mảng (5 điểm)
- Code sạch, có comment, dễ đọc (5 điểm)

### 3.2. Cách nộp bài

1. Đưa mã nguồn lên GitHub
2. Repository cần có cấu trúc rõ ràng:
   ```
   todo-list/
   ├── todo-list.html
   ├── todo-list.css
   └── todo-list.js
   ```
3. Tạo file `README.md` mô tả dự án và hướng dẫn sử dụng
4. Dán link của repository lên phần nộp bài trên hệ thống

---

**Chúc các bạn học viên hoàn thành tốt bài tập! 💪**
