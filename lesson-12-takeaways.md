# Lesson 12 – POM cho API, các style POM & Async/Await

## 1. POM cho API

### 1.1 POM API là gì?
- **Tổ chức** test API theo dạng POM (Page Object Model) để dễ quản lý hơn.

  - **Thuộc tính** = những gì **cần thiết cho API**: fixture `request`, `baseURL`.
  - **Phương thức** = các **hàm gọi API**.

### 1.2 Cấu trúc cơ bản

```ts
import { APIRequestContext } from '@playwright/test';

export class TodoApiPage {
    request: APIRequestContext;

    constructor(request: APIRequestContext) {
        this.request = request;
    }
}
```

> Kiểu của fixture `request` là **`APIRequestContext`** (tương tự `page` có kiểu `Page` ở POM UI).

### 1.3 Bài tập: Get product list (POM API)

**File POM**: [get-product.api.page.ts](get-product.api.page.ts)
```ts
import { APIRequestContext, expect } from '@playwright/test';

export class ProductAPIPage {
    request: APIRequestContext;

    constructor(request: APIRequestContext) {
        this.request = request;
    }

    async getProducts() {
        const productResponse = await this.request.get(
            'https://material.playwrightvn.com/api/product-catalog/v1/products.php'
        );
        expect(productResponse.status()).toBe(200);   // check status code ngay trong POM
        return productResponse.json();                // trả về Promise → bên test sẽ await
    }
}
```

**File test**: [get-product.api.ts](get-product.api.ts)
```ts
import { expect, test } from '@playwright/test';
import { ProductAPIPage } from './get-product.api.page';

test('get product', async ({ request }) => {
    const productAPIPage = new ProductAPIPage(request);       // truyền fixture request vào POM
    const productList = await productAPIPage.getProducts();
    expect(productList.data.products.length).toEqual(10);
});
```

Response trả về có dạng:
```json
{ "success": true, "data": { "products": [ { "id": 1, "name": "Wireless Mouse", ... }, ... ] } }
```
→ danh sách nằm ở `data.products`, đếm số phần tử bằng `.length`.

### 1.4 POM API nâng cao
- **Lưu `baseURL`** làm thuộc tính → khi gọi API chỉ cần nối path, ngắn gọn hơn.
- Thêm thuộc tính **`token`** để lưu lại token, dùng cho các API cần xác thực.

## 2. Các style viết POM

| Style | Ý tưởng |
|-------|---------|
| **Kế thừa** | Page phía sau `extends` page phía trước (vd `LoginPage extends BasePage`) |
| **POM manager** | 1 class trung tâm quản lý & tạo các page object |
| **Return POM** | Method của page này **trả về** page object tiếp theo |

### 2.1 POM manager
- Quản lý **nhiều** page object.
- Các page object được tạo và truy cập từ **một nơi duy nhất**.
- Các page object **độc lập** với nhau.
- Page chỉ được tạo **khi cần thiết**.

```ts
import { Page } from '@playwright/test';
import { LoginPage } from './00-pom-login';
import { DashboardPage } from './00-pom-dashboard';

export class PomManager {
    page: Page;
    constructor(page: Page) {
        this.page = page;
    }

    getLoginPage() {
        return new LoginPage(this.page);
    }

    getDashboardPage() {
        return new DashboardPage(this.page);
    }
}

// Trong test:
const pm = new PomManager(page);
await pm.getLoginPage().login('user', 'pass');
```

### 2.2 Return POM from another POM
- Method của 1 page object **trả về page object khác** → mô phỏng đúng luồng nghiệp vụ.
- Ví dụ luồng: `login > add to cart > checkout > confirm`

```ts
export class LoginReturnPage {
    page: Page;
    constructor(page: Page) {
        this.page = page;
    }

    async login() {
        // ...thao tác đăng nhập
        return new DashboardPage(this.page);   // login xong → sang Dashboard
    }
}

// Trong test: nối chuỗi theo luồng
const dashboardPage = await loginPage.login();
```

## 3. Async, await

### 3.1 Là gì?
**Async/Await** là cách viết code JS/TS để xử lý các tác vụ **bất đồng bộ** (asynchronous) một cách **dễ đọc** hơn.
- **`async`**: đặt **trước function** → biến nó thành async function (**luôn trả về Promise**).
- **`await`**: đặt **trước một Promise** → **chờ** nó hoàn thành rồi mới chạy dòng tiếp theo.

### 3.2 Tại sao cần?
- JS chạy theo cơ chế **Event Loop**, **single thread**: không đứng chờ mà chạy tiếp dòng sau.
- Các thao tác automation đều là network/IO, **tốn thời gian**:
  - Mở trang web: mất vài giây
  - Tìm element: chờ element xuất hiện
  - Click button: chờ animation
  - Gọi API: chờ server phản hồi
- Nếu không `await` → dòng sau chạy khi dòng trước **chưa xong** → test sai / flaky.

### 3.3 Dùng đúng cách

✅ **LUÔN dùng `await`** với:
- `page.goto()`, `page.click()`, `page.fill()`
- `request.get()`, `request.post()`…, `response.json()`, `response.text()`
- `expect()` dạng web-first assertion, vd `await expect(locator).toBeVisible()`
- Bất kỳ method nào **trả về Promise**

❌ **KHÔNG cần `await`** với:
- `page.locator()`: chỉ **tạo** locator, chưa tương tác
- Biến thông thường
- Thao tác đồng bộ (synchronous), vd `response.status()`, `expect(value).toBe(...)` so sánh giá trị thường

```ts
const res = await request.get(url);        // ✅ Promise → await
expect(res.status()).toBe(200);            // ❌ không cần: status() trả về số luôn
const body = await res.json();             // ✅ Promise → await
const btn = page.locator('#submit');       // ❌ không cần: chỉ tạo locator
await btn.click();                         // ✅ thao tác thật → await
```

> Mẹo: hover vào method trong VS Code. Nếu kiểu trả về là `Promise<...>` thì cần `await`.
