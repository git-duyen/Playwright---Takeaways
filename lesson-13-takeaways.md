# Lesson 13 – Object destructuring, Fixture, Test generator & Video recording

## 1. Object destructuring

### 1.1 Là gì?

- Trong JavaScript: **destructuring** = lấy **giá trị** của các **thuộc tính** trong **object** ra thành biến riêng.
- Giúp code **ngắn gọn** hơn.

### 1.2 Giải quyết bài toán gì?
Khi chưa có destructuring, **mỗi thuộc tính tốn một dòng code**:

```js
const myClass = {
    school: 'BBA',
    course: 'Full-stack QA',
};

const school = myClass.school;
const course = myClass.course;
```

Có destructuring thì **tất cả thuộc tính chỉ tốn 1 dòng**:

```js
const { school, course } = myClass;

console.log(school); // => 'BBA'
console.log(course); // => 'Full-stack QA'
```

> Tên biến trong `{ }` phải **trùng tên thuộc tính** của object.

### 1.3 Bài tập: [destructuring.js](destructuring.js)
```js
const student = {
    myName: "Duyen",
    address: "hcm",
};

// Cách cũ: truy cập từng thuộc tính
console.log(student.myName);
console.log(student.address);

// Cách dùng destructuring
const { myName, address } = student;
console.log(myName);   // => 'Duyen'
console.log(address);  // => 'hcm'
```

## 2. Fixture

### 2.1 Fixture là gì?
- Playwright được xây dựng quanh concept **fixture**. `page` và `request` đều là fixture.
- Fixture trong Playwright là cơ chế để:
  - **Tái sử dụng** code setup/teardown
  - **Chia sẻ objects** giữa các test
  - Tạo **môi trường test độc lập**
  - **Mở rộng** built-in fixture (`page`, `context`, `browser`)
  - Nhóm test theo **ngữ nghĩa** thay vì theo **common setup**

### 2.2 Các built-in fixture

| Fixture | Type | Mô tả |
|---------|------|-------|
| `page` | `Page` | Tạo một page riêng biệt cho test. |
| `context` | `BrowserContext` | Tạo một context riêng biệt cho test. Fixture `page` phía trên cũng nằm trong context này. |
| `browser` | `Browser` | Browser dùng chung giữa các test để tối ưu tài nguyên. |
| `browserName` | `string` | Tên browser đang chạy: `chromium`, `firefox` hoặc `webkit`. |
| `request` | `APIRequestContext` | Một `APIRequestContext` instance độc lập (dùng test API). |

### 2.3 Custom 1 fixture
- Dùng **`test.extend()`** để mở rộng test object, sau đó khai báo và implement fixture.

```ts
import { test as base } from '@playwright/test';
// ...

const test = base.extend<{ page2: Page2 }>({
    page2: async ({ }, use) => {
        // ----- SETUP: chạy TRƯỚC test -----
        const page2 = new Page2();
        page2.sayMyName();

        await use(page2);   // đưa page2 cho test dùng, chờ test chạy xong

        // ----- TEARDOWN: chạy SAU test -----
        console.log("after page2");
    }
});

export { test };
```

Ghi nhớ:
- `test as base`: đổi tên `test` gốc thành `base`, rồi tạo `test` mới từ `base.extend(...)`.
- `<{ page2: Page2 }>`: khai báo **tên** và **kiểu** của fixture mới.
- Code **trước `await use()`** là setup, code **sau `await use()`** là teardown.
- Tham số đầu `({ }, use)` cũng là destructuring. Có thể lấy fixture khác ra dùng, vd `({ page }, use)`.
- Test muốn dùng fixture mới phải **import `test` từ file custom** thay vì từ `@playwright/test`:

```ts
import { test } from './my-fixture';

test('demo', async ({ page2 }) => {
    // page2 đã được setup sẵn
});
```

## 3. Test generator (Codegen)

### 3.1 Là gì?
- Là việc **thao tác** trên trình duyệt mà **sinh ra code** (click là sinh ra code).

### 3.2 Giải quyết bài toán gì?
- Cần **code nhanh**.
- Muốn "lười": thao tác tay 1 đoạn rồi để tool sinh code thay mình.

### 3.3 Sử dụng trong Playwright (VS Code extension)
- **Record new**: tạo file mới và bắt đầu record.
- **Record at cursor**: record và sinh code **tại vị trí con trỏ chuột** trong file đang mở.
- **Assertion**: generate ra các câu so sánh (expect) ngay trong lúc record.

> Code sinh ra chỉ là bản nháp. Cần xem lại locator và assertion, đổi tên cho dễ hiểu và tách ra POM nếu cần.

## 4. Video recording

### 4.1 Là gì?
- Là việc **"quay video"** lại toàn bộ quá trình test chạy.

### 4.2 Giải quyết bài toán gì?
- Giúp **debug** test dễ dàng hơn (xem lại test đã làm gì trên màn hình).
- Giúp generate ra **evidence** nhanh chóng.

### 4.3 Sử dụng trong Playwright
Sửa trong file `playwright.config.ts`, mục `use`:

```ts
export default defineConfig({
    use: {
        video: 'on',
    },
});
```

Các mode:

| Mode | Ý nghĩa |
|------|---------|
| `off` | Tắt, không record |
| `on` | Bật, record tất cả các test |
| `retain-on-failure` | Record hết, nhưng **chỉ giữ lại** video của test fail |
| `on-first-retry` | Chỉ record khi test fail và được **retry lần đầu** |

### 4.4 Lưu ý thực tế
- Video lưu ở `test-results/<tên-test>/video.webm` và được đính kèm trong HTML report (`npx playwright show-report`).
- Chỉ test dùng fixture **`page`** mới có video. Test không mở browser thì không có video.
- Mỗi lần chạy, thư mục `test-results/` cũ bị **xoá sạch**.
- Nếu 1 file test bất kỳ bị lỗi cú pháp, cả lần chạy sẽ fail trước khi test nào chạy nên không có video. Nên chạy riêng file của mình: `npx playwright test <đường-dẫn-file>`.
- Thực tế hay dùng `retain-on-failure` để tiết kiệm dung lượng mà vẫn có evidence khi test fail.
