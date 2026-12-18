# Lesson 11 – API Testing với Playwright

## 1. API là gì?

- **API** = **A**pplication **P**rogramming **I**nterface – bộ quy tắc giúp các phần mềm **giao tiếp** với nhau.
- Mô hình: `Client  <── API ──>  Server`
- Ví dụ thực tế:
  - App thời tiết gọi API để lấy dữ liệu thời tiết từ server
  - Website thanh toán gọi API ngân hàng để xử lý giao dịch
  - App đặt xe gọi API Google Maps để hiển thị bản đồ
- API giống **"cầu nối" / "hợp đồng"**: các hệ thống khác nhau làm việc cùng nhau mà **không cần biết chi tiết bên trong** của nhau.

## 2. Tại sao cần test API?

| # | Lý do | Ý nghĩa |
|---|-------|---------|
| 1 | Đảm bảo hoạt động đúng | Trả về dữ liệu chính xác, xử lý logic đúng thiết kế |
| 2 | Phát hiện lỗi sớm | Bắt bug trước khi ảnh hưởng tới frontend / người dùng cuối |
| 3 | Kiểm tra bảo mật | Không bị truy cập trái phép, không lộ dữ liệu nhạy cảm |
| 4 | Kiểm tra hiệu năng | Phản hồi đủ nhanh, chịu tải nhiều request cùng lúc |
| 5 | Tránh phụ thuộc | Test BE độc lập, không cần đợi giao diện FE/Mobile xong |
| 6 | Dễ bảo trì | Sửa code xong chạy lại test để chắc không làm hỏng tính năng cũ (regression) |

## 3. Các thành phần của API

### 3.1 Endpoint (URL)
Địa chỉ để truy cập tài nguyên, ví dụ:
```
https://material.playwrightvn.com/api/todo-app/v1/todos.php
```

### 3.2 HTTP Method – phương thức thao tác

| Method | Mục đích |
|--------|----------|
| `GET` | Lấy dữ liệu |
| `POST` | Tạo mới |
| `PUT` | Cập nhật (toàn bộ) |
| `PATCH` | Cập nhật (một phần) |
| `DELETE` | Xóa |

### 3.3 Request – yêu cầu gửi đi
- **Headers**: thông tin bổ sung (token xác thực, `content-type`, …)
- **Parameters**: tham số trên URL (query params), vd `todo.php?id=12`
- **Body**: dữ liệu gửi lên (JSON, XML, …)

### 3.4 Response – phản hồi trả về
- **Status code**: mã trạng thái
- **Headers**: thông tin phản hồi
- **Body**: dữ liệu trả về (thường là JSON)

Status code hay gặp:

| Nhóm | Ví dụ | Ý nghĩa |
|------|-------|---------|
| 2xx | `200 OK`, `201 Created` | Thành công (201 = tạo mới thành công, hay gặp với POST) |
| 4xx | `400 Bad Request`, `401 Unauthorized`, `404 Not Found` | Lỗi phía client (sai input, thiếu token, không tồn tại) |
| 5xx | `500 Internal Server Error` | Lỗi phía server |

### 3.5 API documentation
- Tài liệu hướng dẫn dùng API: endpoint, HTTP method, URL, body, …
- Phổ biến nhất: **Swagger**.

## 4. JSON – định dạng dữ liệu của API

**JSON** (JavaScript Object Notation): dễ đọc/viết cho cả người và máy, nhẹ, hầu hết ngôn ngữ đều hỗ trợ.

**Object** = các cặp `key: value` trong `{}`:
- **key**: luôn là string, đặt trong **ngoặc kép**, **không được trùng nhau**
- **value**: một trong các kiểu

| Kiểu | Ví dụ |
|------|-------|
| String | `"text"` (bắt buộc ngoặc kép) |
| Number | `123`, `3.14` |
| Boolean | `true`, `false` |
| Null | `null` |
| Object | `{"name": "Phong"}` |
| Array | `["guitar", "code"]` |

```json
{
  "key1": "value1",
  "key2": 123,
  "key3": true,
  "key4": null,
  "key5": { "name": "Phong" },
  "key6": ["guitar", "code"]
}
```

⚠️ **Lưu ý**: **không có dấu phẩy** sau phần tử cuối cùng. JSON gần giống Object của JavaScript nhưng chặt hơn (key bắt buộc ngoặc kép, chỉ dùng `"`, không có `'`).

## 5. "Gọi" API

**Gọi API** = gửi request tới API với các thông tin cần thiết để lấy về kết quả.

| Cách | Công cụ |
|------|---------|
| Command line | cURL |
| Có giao diện | Postman |
| Automation | **Playwright**, RestAssured, JMeter |

Gọi qua Postman: chọn method `GET` → nhập URL → bấm **Send** → xem Body / Headers / Status ở phần response.

## 6. Playwright API Testing

### 6.1 Fixture `request`
- Dùng fixture **`request`** để gọi API **trực tiếp trong code**, **không cần mở trình duyệt**.

```ts
import { test, expect } from '@playwright/test';

test('name', async ({ request }) => {
    // code here
});
```

### 6.2 Đọc response: `text()` vs `json()`

```ts
const url = 'https://material.playwrightvn.com/api/todo-app/v1/todos.php';
const response = await request.get(url);       // gửi request, nhận kết quả

const responseText = await response.text();    // dạng string
const responseJSON = await response.json();    // dạng object  ← thường dùng để assert
```

> Nhớ `await` cho cả `request.get(...)` **và** `response.json()` / `response.text()`, vì cả hai đều trả về Promise.

### 6.3 Kiểm tra (assert)

```ts
const response = await request.get(URL);
expect(response.status()).toBe(200);           // status code

const responseJSON = await response.json();
expect(responseJSON.todos.length).toBe(7);     // số phần tử trả về
```

Một số method hay dùng của `response`: `status()`, `ok()` (true nếu 2xx), `headers()`, `json()`, `text()`.

### 6.4 Cheat sheet CRUD (Todo API)

```ts
const BASE = 'https://material.playwrightvn.com/api/todo-app/v1';

// GET all
await request.get(`${BASE}/todos.php`);

// GET 1 item: id truyền qua query param
await request.get(`${BASE}/todo.php?id=${id}`);

// POST: tạo mới, body truyền qua `data`
await request.post(`${BASE}/todo.php`, {
    data: {
        title: 'Duyen Nguyen',
        description: 'Write comprehensive docs for the API',
        status: 'pending',
        priority: 'high',
        due_date: '2026-10-25T17:00:00',
        user_id: 1,
    },
});

// PUT / PATCH: cập nhật, id nằm trong body
await request.put(`${BASE}/todo.php`,   { data: { id, title: 'New title' } });
await request.patch(`${BASE}/todo.php`, { data: { id, title: 'New title' } });

// DELETE: id nằm trong body
await request.delete(`${BASE}/todo.php`, { data: { id } });
```

### 6.5 Luồng cần authentication (2 bước)
1. Gọi API đăng nhập (`/login`) với username/password → API trả về **token**.
2. Gắn token vào **header** khi gọi các API phía sau. Thiếu header này sẽ bị lỗi (thường là `401`).



