# Lesson 14 – Visual comparison, Test report & Trace, Test emulation, Drag n Drop

## 1. Visual comparison (so sánh ảnh chụp màn hình)

### 1.1 Là gì?
- Playwright **chụp màn hình** trang web rồi **so sánh từng pixel** với một **ảnh gốc (baseline)** đã lưu trước đó.
- Nếu ảnh mới khác ảnh gốc quá ngưỡng cho phép thì test **fail**.

### 1.2 Giải quyết bài toán gì?
- Phát hiện lỗi **giao diện** (vỡ layout, sai màu, mất icon...) mà assertion text/locator không bắt được.

### 1.3 Generate screenshot
```ts
await page.goto('https://playwright.dev');
await expect(page).toHaveScreenshot();             // tên ảnh tự sinh
await expect(page).toHaveScreenshot('home.png');   // tự đặt tên ảnh
```

- **Lần chạy đầu tiên** test sẽ **fail** với thông báo *"A snapshot doesn't exist… writing actual"*. Đây là hành vi bình thường: Playwright chưa có ảnh gốc nên tự tạo ảnh. Từ **lần chạy thứ 2** mới thực sự so sánh.
- Ảnh gốc lưu trong thư mục `<tên-file>.spec.ts-snapshots/`, tên theo dạng `<tên-test>-<số thứ tự>-<project>-<hệ điều hành>.png`.
  - Ví dụ: `simple-test-1-chromium-win32.png`, `simple-test-1-Mobile-Safari-win32.png`
  - Mỗi **browser/project** và mỗi **hệ điều hành** có ảnh gốc riêng.

### 1.4 Update screenshot (khi giao diện thay đổi có chủ đích)
- **Cách 1:** xoá file ảnh cũ rồi chạy lại test.
- **Cách 2:** dùng lệnh terminal:

```bash
npx playwright test --update-snapshots
npx playwright test -g "@IMAGE" --update-snapshots   # chỉ update các test có tag @IMAGE trong tên
```

### 1.5 Mask locator
- Dùng để **che** những vùng hay thay đổi (quảng cáo, banner, thời gian, ảnh random...) để tránh test fail do nội dung động.
- `mask`: mảng các locator cần che.
- `maskColor`: màu của vùng che.

```ts
await page.goto('https://playwrightvn.com');
await expect(page).toHaveScreenshot({
    mask: [
        page.locator('#ads-here'),
    ],
    maskColor: '#070707f1',
});
```

## 2. Test report & Trace

### 2.1 Test report
- Cấu hình `reporter: 'html'` trong config, sau khi chạy xem bằng:

```bash
npx playwright show-report
```

### 2.2 Trace
- **Trace viewer** ghi lại **từng bước** của test: action, ảnh DOM trước/sau mỗi bước, console, network, thời gian chạy...
- Bật trong config:

```ts
use: {
    trace: 'on',   // hoặc 'retain-on-failure', 'on-first-retry'
},
```

- Mở trace: vào HTML report, chọn test rồi mở mục **Trace**, hoặc dùng lệnh `npx playwright show-trace <đường-dẫn>/trace.zip`.
- So với video, trace giúp debug **chi tiết hơn** vì xem được DOM, locator và network ở từng bước.

## 3. Test emulation

### 3.1 Là gì?
- **Giả lập** môi trường người dùng khác nhau mà không cần thiết bị thật.

### 3.2 Các loại emulation
| Loại | Ý nghĩa | Ví dụ cấu hình (`use`) |
|------|---------|------------------------|
| Devices | Giả lập thiết bị có sẵn (viewport, userAgent, touch...) | `...devices['iPhone 13']` |
| Viewport | Kích thước màn hình | `viewport: { width: 1280, height: 720 }` |
| Locale & timezone | Ngôn ngữ, múi giờ | `locale: 'vi-VN'`, `timezoneId: 'Asia/Ho_Chi_Minh'` |
| Color scheme | Chế độ sáng/tối | `colorScheme: 'dark'` |
| Geolocation | Vị trí GPS | `geolocation: { latitude: 10.76, longitude: 106.66 }` |
| Permission | Cấp quyền cho trang | `permissions: ['notifications', 'microphone', 'geolocation']` |

- Muốn dùng `geolocation` thì phải cấp quyền `'geolocation'` trong `permissions`.
- Giả lập theo device thường khai báo trong `projects` để chạy cùng 1 test trên nhiều thiết bị:

```ts
projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'Mobile Safari', use: { ...devices['iPhone 12'] } },
],
```

- Tài liệu:
  - Permission: https://playwright.dev/docs/api/class-browsercontext#browser-context-grant-permissions
  - Emulation: https://playwright.dev/docs/emulation

## 4. Drag n Drop

### 4.1 Cách 1: `dragTo` (ngắn gọn, nên dùng)
```ts
await page.locator('#item-to-be-dragged').dragTo(page.locator('#item-to-drop-at'));
```

### 4.2 Cách 2: kéo thả thủ công bằng mouse
Dùng khi `dragTo` không hoạt động hoặc cần điều khiển từng bước:

```ts
await page.locator('#item-to-be-dragged').hover();   // di chuột tới phần tử cần kéo
await page.mouse.down();                             // nhấn giữ chuột
await page.locator('#item-to-drop-at').hover();      // di chuột tới vị trí thả
await page.mouse.up();                               // thả chuột
```

### 4.3 Bài tập: [dragndrop.spec.ts](dragndrop.spec.ts)
Kéo 4 mảnh ghép vào đúng ô trên trang https://material.playwrightvn.com/05-xpath-drag-and-drop.html

```ts
for (let i = 1; i <= 4; i++) {
    const fromLoc = page.locator(`#piece-${i}`);                 // CSS: chọn theo id
    const toLoc = page.locator(`//div[@data-piece='${i}']`);     // XPath: chọn theo attribute
    await fromLoc.dragTo(toLoc);
}
```
