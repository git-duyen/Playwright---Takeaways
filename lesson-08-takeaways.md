# Bài 08: Test group/suite, Hooks, Assertion/Web-first Assertion



## 1. Test group / suite

Playwright dùng `test.describe()` để nhóm các test case liên quan lại thành một suite. Mục đích: tổ chức test rõ ràng theo tính năng, và để hooks (`beforeEach`, `afterEach`...) chỉ áp dụng cho nhóm đó.

```ts
import { test } from '@playwright/test'

test.describe("Material site", async() => {
    test("User register page", async({page}) => {
        console.log("demo test user register page");
    });

    test("Product page", async({page}) => {
        console.log("demo product page");
    });
});
```

## 2. Hooks


- Hooks dùng để chạy code **trước/sau** test hoặc suite — thường để setup dữ liệu, đăng nhập, dọn dẹp sau khi test xong.  
- Giúp code gọn gàng, ngắn gọn hơn

```ts
import { test } from '@playwright/test'
test.describe("Material site", async () => {

    //Chạy 1 lần duy nhất trước khi chạy các test
    test.beforeAll(async({}) => {
        console.log("code sẽ chạy 1 lần duy nhất trước khi chạy các test");
    })

    // chạy trước khi chạy 1 test trong test suite
    test.beforeEach(async ({ page }) => {  
        await test.step("go to website material", async () => {
            await page.goto("https://material.playwrightvn.com/");
        });
    });

    //chạy sau khi chạy mỗi test trong test suite
    test.afterEach(async({page}) => { 
        await test.step("go to google page", async() =>{
            await page.goto("https://google.com");
        });
     });

     //Chạy 1 lần duy nhất sau tất cả các test đã chạy
     test.afterAll(async({}) =>{
        console.log("Đã chạy hết tất cả các test");
     });
    
    test("Registration page", async ({ page }) => {
        // await test.step("go to website material", async () => {
        //     await page.goto("https://material.playwrightvn.com/");
        // });

        await test.step("Enter registration page", async () => {
            await page.locator("//a[@href='01-xpath-register-page.html']").click();
        });
    });

    test("Product page", async ({ page }) => {
        // await test.step("go to website material", async () => {
        //     await page.goto("https://material.playwrightvn.com/");
        // });

        await test.step("Enter product page", async () => {
            await page.locator("//a[@href='02-xpath-product-page.html']").click();
        });
    });
});
```

### Thứ tự chạy hooks

```
beforeAll
  → beforeEach → [test 1] → afterEach
  → beforeEach → [test 2] → afterEach
  → ...
afterAll
```

### Lưu ý quan trọng

- `beforeAll` / `afterAll` chạy **1 lần cho cả file/suite**, không nhận lại fixture theo từng test (không dùng `page` trực tiếp được vì `page` là fixture theo từng test — nếu cần dùng page trong `beforeAll` phải tự tạo browser context).
- `beforeEach` / `afterEach` chạy **lại từ đầu cho mỗi test**, có thể nhận đầy đủ fixtures (`page`, `context`, `request`...).
- Có thể khai báo hooks ở file `test` cấp cao nhất (áp dụng toàn bộ file) hoặc bên trong `describe` (chỉ áp dụng cho suite đó).
- `Best practice`: nên khai báo tất cả các hook ở cùng 1 khu ở trên để dễ quản lý code, tránh các lỗi vặt

## 3. Assertion & Web-first assertion

### Assertion 

Dùng khi so sánh giá trị **đã có sẵn** (string, number, boolean, array...), **không cần** `await`:

```ts
import {expect, test} from '@playwright/test'

test("demo expect", async()=>{
    expect(1+2).toEqual(3);

    const arr = [1,2,3];
    expect(arr).toHaveLength(3);

    const str = "Hello Viet Nam";
    expect(str).toContain("Nam");
});

test("Material page - non web-assertion", async({page}) =>{
    await page.goto ("https://material.playwrightvn.com/");
    const title = await page.title();
    expect(title).toContain("Playwright Việt Nam");

});
```

→ Bản thân dòng `expect(...).toXxx(...)` ở đây **không await**, vì matcher chạy đồng bộ, trả kết quả ngay.

### Web-first assertion (bất đồng bộ, có auto-retry)

Khi assertion nhắm vào một `Locator` hoặc `Page` (kiểm tra trạng thái UI), Playwright dùng **web-first assertion** — tự động **poll/retry** cho đến khi điều kiện đúng hoặc hết timeout (mặc định 5s). Các assertion này **luôn trả về Promise → bắt buộc `await`**.

```ts
test("Material page - non web assertion", async({page}) =>{
    await page.goto("https://material.playwrightvn.com/019-enable-form.html");
    const submitButton = page.locator('//button[@id="submitButton"]');
    await expect(submitButton).toBeEnabled({timeout:10_000});
})

test("Material page - text & contain", async({page}) =>{
    await page.goto("https://material.playwrightvn.com/02-xpath-product-page.html");
    const pageContain = page.locator('body');
    await expect(pageContain).toContainText("Product 1",{timeout:2_000});
});
```

> Quên `await` trước web-first assertion là lỗi rất phổ biến: test vẫn "pass" dù assertion chưa kịp chạy xong, vì Playwright chỉ tạo ra Promise chứ chưa chờ nó resolve.


### Custom timeout cho 1 assertion cụ thể

```ts
await expect(locator).toBeVisible({ timeout: 10_000 });
```