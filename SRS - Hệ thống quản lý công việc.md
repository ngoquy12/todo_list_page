# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)

**Dự án:** Mini Project - Quản Lý Công Việc (Todo List)  
**Tên hệ thống:** Hệ Thống Quản Lý Công Việc

---

## 1. Giới thiệu

### 1.1 Mục đích

Tài liệu này mô tả các yêu cầu chức năng và phi chức năng của hệ thống "Hệ Thống Quản Lý Công Việc (Todo List)". Mục tiêu của dự án là xây dựng một ứng dụng web giúp quản lý danh sách công việc thông qua các chức năng như thêm, sửa, xóa công việc, đánh dấu hoàn thành, và hiển thị thông tin công việc.

Ứng dụng sẽ sử dụng **DOM (Document Object Model)**, **Event Handling**, **Array**, và **Function** để xây dựng hệ thống quản lý công việc tương tác. Người dùng sẽ tương tác với ứng dụng qua giao diện web với HTML, CSS và JavaScript, bao gồm input, button, checkbox và các phần tử tương tác khác.

### 1.2 Đối tượng sử dụng

- **Người dùng:** Những người học JavaScript và DOM manipulation muốn thực hành với các cấu trúc dữ liệu như object, array và xử lý sự kiện.
- **Nhà phát triển:** Người bảo trì và cập nhật hệ thống.

### 1.3 Giới hạn và Phạm vi

**Phạm vi:** Ứng dụng là một phần mềm web chạy trên trình duyệt, sử dụng HTML, CSS và JavaScript thuần (Vanilla JS) để quản lý danh sách công việc với giao diện người dùng tương tác.

**Công nghệ:**
- HTML5 cho cấu trúc
- CSS3 cho giao diện
- JavaScript thuần (Vanilla JS) cho logic và DOM manipulation

**Hạn chế:**
- Dữ liệu được lưu trữ trong mảng JavaScript trong suốt thời gian chạy ứng dụng, không sử dụng cơ sở dữ liệu hoặc localStorage (phiên bản cơ bản).
- Ứng dụng chạy hoàn toàn trên client-side, không có backend server.

---

## 2. Mô tả hệ thống

Hệ thống sẽ bao gồm các thành phần chính sau:

### 2.1 Giao diện người dùng (UI)

Giao diện người dùng được thiết kế hiện đại, thân thiện với các thành phần sau:

**Cấu trúc giao diện:**
- **Header:** Chứa tiêu đề ứng dụng, ô input nhập công việc và nút "Thêm"
- **Body:** Hiển thị danh sách các công việc với checkbox, tên công việc, nút sửa và nút xóa
- **Footer:** Hiển thị số lượng công việc hoàn thành và badge "Hoàn thành tất cả"

**Đặc điểm giao diện:**
- Căn giữa màn hình
- Sử dụng màu sắc sáng, hài hòa
- Responsive design cho các thiết bị khác nhau
- Animation mượt mà cho các thao tác

### 2.2 Các chức năng chính của hệ thống

#### 2.2.1 Thêm công việc mới
Người dùng nhập tên công việc vào ô input và nhấn nút "Thêm" hoặc phím Enter. Hệ thống sẽ:
- Validate dữ liệu đầu vào (không cho phép thêm công việc rỗng)
- Thêm công việc mới vào mảng dữ liệu
- Render lại danh sách công việc
- Xóa nội dung input và focus vào ô nhập

#### 2.2.2 Hiển thị danh sách công việc
Hệ thống hiển thị tất cả công việc trong mảng dữ liệu, mỗi công việc bao gồm:
- Checkbox để đánh dấu hoàn thành
- Tên công việc (gạch ngang nếu đã hoàn thành)
- Nút "Sửa" để chỉnh sửa
- Nút "Xóa" để xóa công việc

#### 2.2.3 Đánh dấu hoàn thành/chưa hoàn thành
Người dùng click vào checkbox để:
- Đánh dấu công việc đã hoàn thành hoặc chưa hoàn thành
- Cập nhật trạng thái trong mảng dữ liệu
- Áp dụng style gạch ngang cho công việc đã hoàn thành
- Cập nhật số đếm ở footer

#### 2.2.4 Sửa thông tin công việc
Người dùng click nút "Sửa" để:
- Chuyển sang chế độ chỉnh sửa với input hiển thị nội dung hiện tại
- Hiển thị nút "Lưu" và "Hủy"
- Cho phép nhấn Enter để lưu, Escape để hủy
- Validate dữ liệu (không cho phép lưu nội dung rỗng)
- Cập nhật công việc trong mảng và render lại

#### 2.2.5 Xóa công việc
Người dùng click nút "Xóa" để:
- Hiển thị hộp thoại xác nhận
- Xóa công việc khỏi mảng dữ liệu sau khi xác nhận
- Render lại danh sách công việc
- Cập nhật footer

#### 2.2.6 Cập nhật Footer và Badge hoàn thành
Hệ thống tự động:
- Đếm số công việc đã hoàn thành / tổng số công việc
- Hiển thị badge "Hoàn thành tất cả" với icon check màu xanh khi tất cả công việc đã hoàn thành
- Áp dụng animation khi badge xuất hiện

---

## 3. Yêu cầu hệ thống

### 3.1 Phần cứng
- Máy tính cá nhân (PC/Laptop) hoặc thiết bị di động có kết nối Internet.

### 3.2 Phần mềm
- **Trình duyệt web:** Google Chrome, Mozilla Firefox, Safari, Microsoft Edge (Phiên bản mới nhất để hỗ trợ tốt HTML5, CSS3 và JavaScript ES6+).
- **Công cụ phát triển:** Visual Studio Code (hoặc bất kỳ trình soạn thảo mã nguồn nào).

### 3.3 Công nghệ sử dụng
- **Ngôn ngữ đánh dấu:** HTML5 (Semantic HTML)
- **Ngôn ngữ định dạng:** CSS3 (Vanilla CSS, Flexbox, Animation)
- **Ngôn ngữ lập trình:** JavaScript thuần (Vanilla JS, ES6+)
- **Kỹ thuật:**
  - DOM Manipulation (getElementById, querySelector, createElement, appendChild)
  - Event Handling (addEventListener, click, keypress, change)
  - Array Methods (push, filter, find, forEach)
  - Dynamic Rendering

---

## 4. Thiết kế giao diện (UI Design)

### 4.1 Cấu trúc chung (Layout)

Giao diện được thiết kế theo mô hình **centered container** với 3 phần chính:

```
┌─────────────────────────────────────┐
│           HEADER                    │
│  ┌─────────────────────────────┐   │
│  │ 📝 Quản Lý Công Việc        │   │
│  │ ┌──────────────┐  ┌──────┐ │   │
│  │ │ Input...     │  │ Thêm │ │   │
│  │ └──────────────┘  └──────┘ │   │
│  └─────────────────────────────┘   │
├─────────────────────────────────────┤
│           BODY                      │
│  ┌─────────────────────────────┐   │
│  │ ☐ Công việc 1  [Sửa] [Xóa] │   │
│  │ ☑ Công việc 2  [Sửa] [Xóa] │   │
│  │ ☐ Công việc 3  [Sửa] [Xóa] │   │
│  └─────────────────────────────┘   │
├─────────────────────────────────────┤
│           FOOTER                    │
│  2 / 3 công việc hoàn thành         │
│                    ✅ Hoàn thành!   │
└─────────────────────────────────────┘
```

### 4.2 Chi tiết các phần

#### 4.2.1 Header
- **Background:** Màu sáng tương thích (ví dụ: Teal #26A69A)
- **Tiêu đề:** "📝 Quản Lý Công Việc" - font lớn, màu trắng
- **Input group:**
  - Input text: Placeholder "Nhập công việc mới...", border-radius bo tròn
  - Button "Thêm": Màu xanh lá (#66BB6A), có hiệu ứng hover

#### 4.2.2 Body (Task List)
- **Container:** Background trắng, padding 20px
- **Empty state:** Hiển thị icon và text khi chưa có công việc
- **Task item:** Mỗi công việc bao gồm:
  - Checkbox: Accent color xanh lá
  - Text: Font 16px, gạch ngang nếu completed
  - Button Sửa: Màu xanh ngọc (#26A69A)
  - Button Xóa: Màu đỏ sáng (#EF5350)
- **Hover effect:** Background thay đổi, transform translateX
- **Animation:** Slide in khi thêm công việc mới

#### 4.2.3 Footer
- **Background:** Màu xám nhạt (#f8f9fa)
- **Task counter:** Hiển thị "X / Y công việc hoàn thành"
- **Completion badge:** 
  - Hiển thị khi tất cả công việc hoàn thành
  - Background xanh lá (#66BB6A)
  - Icon check ✅
  - Text "Hoàn thành tất cả!"

### 4.3 Responsive Design
- **Desktop (> 600px):** Full width với max-width 600px
- **Mobile (≤ 600px):**
  - Input và button xếp theo cột
  - Task actions full width
  - Footer xếp theo cột

---

## 5. Cấu trúc dữ liệu

### 5.1 Task Object
Mỗi công việc được lưu trữ dưới dạng object:

```javascript
{
  id: number,        // ID duy nhất (auto-increment)
  text: string,      // Nội dung công việc
  completed: boolean // Trạng thái hoàn thành (true/false)
}
```

### 5.2 Tasks Array
Danh sách công việc được lưu trong mảng:

```javascript
let tasks = [
  { id: 1, text: "Học JavaScript", completed: false },
  { id: 2, text: "Làm bài tập DOM", completed: true },
  { id: 3, text: "Ôn tập CSS", completed: false }
];
```

---

## 6. Triển khai (Deployment)

### 6.1 Môi trường phát triển
- Mã nguồn được viết và kiểm thử trên máy cục bộ (Localhost) thông qua Visual Studio Code.
- Quản lý phiên bản mã nguồn: Sử dụng Git (cơ bản).
- Kiểm thử: Sử dụng trình duyệt Chrome DevTools.

### 6.2 Môi trường triển khai
- **Nền tảng triển khai:** GitHub Pages
- **Quy trình triển khai:**
  1. Tạo repository trên GitHub (Ví dụ: `todo-list-app`)
  2. Đẩy các file `todo-list.html`, `todo-list.css`, `todo-list.js` lên repository
  3. Bật tính năng GitHub Pages trong phần Settings
  4. Lấy đường dẫn URL (Ví dụ: `https://username.github.io/todo-list-app`) để nộp bài và kiểm tra

### 6.3 Cấu trúc thư mục

```
todo-list-app/
├── todo-list.html      # File HTML chính
├── todo-list.css       # File CSS styling
├── todo-list.js        # File JavaScript logic
└── README.md           # Tài liệu hướng dẫn
```

---

## 7. Tính năng và Tiêu chí đánh giá

### 7.1 Tính năng chức năng

#### Chức năng chính:
1. **Thêm công việc:** Nhập tên công việc và thêm vào danh sách
2. **Hiển thị danh sách:** Render tất cả công việc từ mảng
3. **Đánh dấu hoàn thành:** Toggle trạng thái completed qua checkbox
4. **Sửa công việc:** Chỉnh sửa tên công việc với chế độ edit
5. **Xóa công việc:** Xóa công việc với xác nhận
6. **Cập nhật footer:** Tự động đếm và hiển thị badge

#### Tính đúng đắn:
- Validation đầu vào (không cho phép thêm/sửa công việc rỗng)
- Xử lý chính xác các thao tác CRUD
- Đồng bộ giữa mảng dữ liệu và giao diện
- Cập nhật real-time khi có thay đổi

### 7.2 Tính năng phi chức năng

#### Tính tương thích:
- Hoạt động tốt trên các trình duyệt phổ biến (Chrome, Firefox, Edge, Safari)
- Responsive trên các thiết bị (Desktop, Tablet, Mobile)

#### Tính khả dụng:
- Giao diện trực quan, dễ sử dụng
- Feedback rõ ràng cho mọi thao tác
- Animation mượt mà, không gây khó chịu
- Accessibility: Sử dụng semantic HTML

#### Hiệu năng:
- Render nhanh với danh sách công việc nhỏ và vừa
- Không lag khi thao tác

### 7.3 Tiêu chí đánh giá

#### Giao diện (30 điểm)
- Giao diện căn giữa màn hình, đẹp mắt (10 điểm)
- Sử dụng màu sắc hài hòa, tương thích (10 điểm)
- Responsive, hiển thị tốt trên các thiết bị (10 điểm)

#### Chức năng (50 điểm)
- Thêm công việc mới (10 điểm)
- Hiển thị danh sách công việc (10 điểm)
- Đánh dấu hoàn thành (10 điểm)
- Sửa công việc (10 điểm)
- Xóa công việc (10 điểm)

#### Kỹ thuật (20 điểm)
- Sử dụng DOM manipulation đúng cách (10 điểm)
- Quản lý dữ liệu bằng mảng (5 điểm)
- Code sạch, có comment, dễ đọc (5 điểm)

---

## 8. Mã nguồn và Chú thích

### 8.1 Yêu cầu về mã nguồn

- **HTML:** Chuẩn W3C, sử dụng semantic tags
- **CSS:** Thụt đầu dòng rõ ràng, tổ chức theo sections
- **JavaScript:** 
  - Sử dụng ES6+ syntax
  - Đặt tên biến, hàm rõ ràng (camelCase)
  - Thụt đầu dòng 4 spaces
  - Comment cho các phần quan trọng

### 8.2 Cấu trúc JavaScript

```javascript
// 1. Khai báo biến toàn cục
let tasks = [];
let taskIdCounter = 1;

// 2. Lấy các phần tử DOM
const taskInput = document.getElementById('taskInput');
const addBtn = document.getElementById('addBtn');
// ...

// 3. Hàm khởi tạo
function init() { }

// 4. Các hàm chức năng
function addTask() { }
function renderTasks() { }
function createTaskElement(task) { }
function toggleTask(taskId) { }
function editTask(taskId) { }
function saveTask(taskId, newText) { }
function deleteTask(taskId) { }
function updateFooter() { }

// 5. Khởi chạy ứng dụng
init();
```

---

## 9. Kết luận

Tài liệu này mô tả yêu cầu phần mềm cho dự án Mini Project "Quản Lý Công Việc (Todo List)" với các thao tác cơ bản sử dụng **DOM manipulation**, **Event handling**, **Array**, và **Function** trong JavaScript. 

Dự án này giúp người học:
- Thực hành các thao tác CRUD (Create, Read, Update, Delete)
- Hiểu rõ cách thao tác với DOM
- Xử lý các sự kiện người dùng
- Quản lý dữ liệu với Array
- Xây dựng giao diện tương tác với HTML, CSS, JavaScript

Từ đó cải thiện khả năng phát triển ứng dụng web front-end với JavaScript thuần.

---

**Phiên bản:** 1.0  
**Ngày tạo:** 12/01/2026  
**Người tạo:** [Tên giảng viên/Tổ chức]
