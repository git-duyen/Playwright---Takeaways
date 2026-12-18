# Takeaways Bài 10 — TypeScript & Page Object Model (POM)

## 1. TypeScript vs JavaScript

**TypeScript (TS) là superset của JavaScript (JS)**, tức là JS được mở rộng thêm.

- JS **“dễ dãi”** quá → dễ sinh lỗi.
- TS ra đời để **“khó tính”** hơn → bắt lỗi sớm và giảm lỗi.

### Tại sao dùng TypeScript?

| Ưu điểm | Ý nghĩa |
|---|---|
| Có hệ thống kiểu dữ liệu | Khai báo rõ biến là `string`, `number`, … |
| IDE gợi ý tốt hơn | Hover vào `page.goto` sẽ thấy `url: string, options?` và kiểu trả về `Promise<Response \| null>` |
| Phát hiện lỗi sớm | Gõ sai tên thuộc tính thì bị báo lỗi **ngay khi viết code**, không đợi đến lúc chạy |
| Interface & type alias | Tự định nghĩa kiểu dữ liệu |
| OOP features | class, extends, access modifier (`private`, `public`…) |
| Generic | Kiểu dữ liệu tổng quát (Playwright dùng rất nhiều) |

```ts
// Js
const jsName = "Phong";

// Ts: khai báo kiểu sau dấu ":"
const tsName: string = "Phong";
```

Ví dụ **phát hiện lỗi sớm**:

```ts
type User = {
    name: string;
    age: number;
};

function greet(user: User) {
    console.log(user.name);
    console.log(user.email); // ❌ LỖI: 'email' không tồn tại trong type User
}
```

### Chạy code TypeScript

Code TS **phải được biên dịch (compile) sang JS** rồi mới chạy được.

```
 file.ts  ──(tsc)──►  file.js  ──(node)──►  kết quả
```

```bash
npm install -D typescript      # cài TypeScript (dev dependency)
npx tsc <file_path>.ts         # biên dịch .ts -> sinh ra file .js cùng tên
node <file_path>.js            # chạy file .js

# Cách nhanh: chạy trực tiếp file .ts, không cần compile tay
npx tsx <file_path>.ts
```

---

## 2. Define type: `type` và `interface`

Trong TS có thể tự định nghĩa **“kiểu dữ liệu”** bằng `type` hoặc `interface`.
→ Code **rõ ràng, dễ đọc** hơn (tinh thần *Clean Code*).

### `type`

```ts
type <TypeName> = {
    prop1: dataType1;
    prop2: dataType2;
    ...
}
```

### `interface` (lưu ý: **không có dấu `=`**)

```ts
interface <InterfaceName> {
    prop1: dataType1;
    prop2: dataType2;
}
```

### Ví dụ:

```ts
// Dùng type
type Gold = {
    loaivang: string;
    giamua: number;
    giaban: number;
}

const vangsjc: Gold = {
    loaivang: "SJC",
    giamua: 10,
    giaban: 12,
}

// Dùng interface
interface Gold2 {
    loaivang: string;
    giamua: number;
    giaban: number;
}

const vangmieng: Gold2 = {   
    loaivang: 'vangmieng',
    giamua: 30,
    giaban: 40,
}
```



### Định nghĩa kiểu cho method

```ts
interface ObjectWithMethod {
    sum(a: number, b: number): number;
//  ^tên   ^kiểu tham số          ^kiểu trả về
}
```

### So sánh `type` và `interface`

| | `type` | `interface` |
|---|---|---|
| Mục đích | Định nghĩa cấu trúc dữ liệu | Định nghĩa cấu trúc dữ liệu |
| Cú pháp | Có dấu `=` | **Không** có dấu `=` |
| Khai báo lại cùng tên | ❌ Báo lỗi trùng tên | ✅ Được, TS tự gộp các khai báo lại (declaration merging) |
| Mở rộng | Dùng `&` (intersection) | Dùng `extends` |
| Union (`A \| B`) | ✅ Linh hoạt | ❌ Không tự khai báo union được |

```ts
// Union type: chỉ nhận 1 trong các giá trị liệt kê
type Status = "active" | "inactive" | "pending";
const myStatus: Status = "active";      // ✅
// const s2: Status = "done";           // ❌ lỗi

// Mở rộng interface
interface Animal { name: string; }
interface Dog extends Animal { breed: string; }

// Mở rộng type bằng intersection
type Animal2 = { name: string };
type Dog2 = Animal2 & { breed: string };
```

> 💡 **Best practice:** mô tả hình dạng object/class thì dùng `interface`. Cần union hoặc kết hợp kiểu thì dùng `type`.

---

## 3. Class

**Class** dùng để **mô hình hóa một đối tượng**:
- **Property (thuộc tính):** đặc tính của đối tượng (name, email, age…)
- **Method (phương thức):** hành động mà đối tượng có thể làm (getInfo, isAdult…)

### Chưa dùng class: dữ liệu và hàm nằm rời rạc

```ts
const user1 = { name: "An", email: "an@example.com", age: 25 };

function getUserInfo(user: { name: string; email: string; age: number }): string {
    return `${user.name} (${user.email}) - ${user.age} tuổi`;
}
function isAdult(user: { age: number }): boolean {
    return user.age >= 18;
}

console.log(getUserInfo(user1));   // phải truyền user vào mỗi lần gọi
```

### Dùng class: gói thuộc tính và phương thức vào một chỗ

```ts
class User {
    // 1. Thuộc tính
    email: string;
    name: string;
    age: number;

    // 2. Hàm khởi tạo: chạy khi gọi "new User(...)"
    constructor(name: string, email: string, age: number) {
        this.name = name;      // this = chính đối tượng đang được tạo
        this.email = email;
        this.age = age;
    }

    // 3. Phương thức: "dính liền" vào đối tượng
    getInfo(): string {
        return `${this.name} (${this.email}) - ${this.age} tuổi`;
    }

    isAdult(): boolean {
        return this.age >= 18;
    }

    updateEmail(newEmail: string) {
        this.email = newEmail;
    }
}

// Khởi tạo gọn trong 1 dòng
const user1 = new User("An", "an@example.com", 25);
console.log(user1.getInfo());   // gọi method trực tiếp trên đối tượng
console.log(user1.isAdult());
user1.updateEmail("an-newemail@gmail.com");
```

| Thuật ngữ | Giải thích |
|---|---|
| `class` | Bản thiết kế, khuôn mẫu |
| `new` | Tạo ra một **đối tượng (object / instance)** từ class |
| `constructor` | Hàm chạy tự động khi `new`, dùng để gán giá trị ban đầu |
| `this` | Trỏ tới chính đối tượng hiện tại |

---

## 4. Kế thừa: `extends` & `super()`

**`extends` = kế thừa (inheritance).** Class con được **thừa hưởng toàn bộ thuộc tính và phương thức** của class cha, và có thể thêm thuộc tính/phương thức riêng.

**`super(...)` = gọi hàm khởi tạo (constructor) của class cha.**

```
Person (cha)                       Student (con)
├─ personName, personAge, gender   ├─ (kế thừa) personName, personAge, gender
└─ getPersonInfo()      ──────►    ├─ (riêng)   standard, collegeName, grade
                       extends     ├─ (kế thừa) getPersonInfo()
                                   └─ (riêng)   getStudentInfo(), getGrade()...
```

### Ví dụ:

```ts
class LoginPage {
    usernameLoc: string;
    passwordLoc: string;
    rememberMeLoc: string;
    btnLoginLoc: string;

    constructor(param1: string, param2: string, param3: string, param4: string) {
        this.usernameLoc = param1;
        this.passwordLoc = param2;
        this.rememberMeLoc = param3;
        this.btnLoginLoc = param4;
    }

    fillUsername(username: string) {
        console.log('Filling username', username);
    }
    // fillPassword(), clickRememberMe(), clickBtnLogin() ...
}

class DashboardPage extends LoginPage {
    headingLoc: string;                       // thuộc tính riêng của class con

    constructor(headingLoc: string, param1: string, param2: string, param3: string, param4: string) {
        super(param1, param2, param3, param4); // gọi constructor của LoginPage
        this.headingLoc = headingLoc;          // gán thuộc tính riêng
    }

    clickMenu(menuName: string) {             // method riêng
        console.log('Menu name', menuName);
    }
}

const dashboardObject = new DashboardPage("1", "2", "3", "4", "5");
dashboardObject.fillUsername('Duyen');  // ✅ dùng được method của class cha
```

> ⚠️ **Quy tắc `super()`:** trong constructor của class con, phải gọi `super(...)` **trước** khi dùng `this`. Nếu không, TS sẽ báo lỗi.

Chạy thử: `npx tsx "02- LoginPage.ts"` (tên file có dấu cách nên phải để trong ngoặc kép).

---

## 5. Page Object Model (POM)

### POM là gì?

POM là một **design pattern**, một cách tổ chức code test cho **“sạch đẹp, dễ bảo trì”**.

**Hiểu đơn giản: mỗi trang web = 1 class**, trong đó:
- **Properties:** các thành phần (locator) của trang web
- **Methods:** các hành động trên trang web, **luôn bắt đầu bằng động từ**

Ví dụ với trang Login WordPress:

| Thành phần trên trang | Method |
|---|---|
| Ô Username | `fillUsername()` |
| Ô Password | `fillPassword()` |
| Checkbox Remember Me | `clickRememberMe()` |
| Nút Log In | `clickLogin()` |
| Link “Lost your password?” | `clickForgotPassword()` |
| Link “← Go to …” | `clickGoBack()` |

### ❌ Khi KHÔNG dùng POM

```ts
test('Login test', async ({ page }) => {
    await page.goto('https://example.com/login');
    await page.fill('#username', 'admin');
    await page.fill('#password', 'password123');
    await page.click('button[type="submit"]');
});

test('Login với sai password', async ({ page }) => {
    await page.goto('https://example.com/login');
    await page.fill('#username', 'admin');        // lặp lại
    await page.fill('#password', 'wrongpassword'); // lặp lại
    await page.click('button[type="submit"]');    // lặp lại
});
```

- ❌ Locator bị **lặp lại** ở nhiều nơi
- ❌ UI thay đổi thì phải **sửa ở nhiều test**
- ❌ Code dài dòng, khó đọc
- ❌ Khó maintain khi có nhiều test
- ❌ Không tái sử dụng được code

### ✅ Khi dùng POM

| Lý do | Giải thích |
|---|---|
| 1. Dễ maintain (bảo trì) | Locator tập trung ở một chỗ, UI đổi thì chỉ sửa trong class |
| 2. Code dễ đọc hơn | `loginPage.login('admin', '123')` đọc như câu tiếng Anh |
| 3. Tái sử dụng (Reusability) | Viết method một lần, gọi ở nhiều test |

### Ví dụ:

```ts
import { Page } from '@playwright/test';

export class MyLoginPage {          // export để file test import được
    page: Page;                      // đối tượng page của Playwright

    // Properties = locators (tập trung 1 chỗ)
    logoXpath: string = "//img[@class='imageLogo']";
    usernameXpath: string = "//input[@id='user_login']";
    passwordXpath: string = "//input[@id='user_pass']";
    rememberMeXpath: string = "//input[@id='remember_me']";
    LoginXpath: string = "//input[@id='wp-submit']";

    constructor(page: Page) {
        this.page = page;            // nhận page từ test truyền vào
    }

    // Methods = hành động (async vì thao tác Playwright trả về Promise)
    async fillUsername(username: string) {
        await this.page.locator(this.usernameXpath).fill(username);
    }

    async fillPassword(password: string) {
        await this.page.locator(this.passwordXpath).fill(password);
    }

    async loginButton() {
        await this.page.locator(this.LoginXpath).click();
    }
}
```

### Cách viết ngắn: parameter property

Slide dùng cách viết rút gọn sau, tương đương với khai báo `page: Page;` rồi gán `this.page = page`:

```ts
import { Page } from '@playwright/test';

export class LoginPage {
    constructor(private page: Page) {}
}
```

> `private` có nghĩa là `page` chỉ dùng được **bên trong class**. Vì vậy ở file test sẽ **không** gọi được `loginPage.page.goto(...)`. Cách xử lý là viết thêm một method `navigate()` trong class.

### Mẫu POM đầy đủ (theo slide)

```ts
export class LoginPage {
    page: Page;
    // Locators tập trung ở một chỗ
    usernameInput = '#username';
    passwordInput = '#password';
    loginButton = 'button[type="submit"]';
    logoutButton = '#logout-button';
    errorMessage = '.error';

    constructor(page: Page) { this.page = page; }

    async navigate() {
        await this.page.goto('https://example.com/login');
    }

    // Gộp nhiều bước thành 1 method nghiệp vụ
    async login(username: string, password: string) {
        await this.page.fill(this.usernameInput, username);
        await this.page.fill(this.passwordInput, password);
        await this.page.click(this.loginButton);
    }

    async getErrorMessage() {
        return await this.page.locator(this.errorMessage).textContent();
    }

    async logout() {
        await this.page.click(this.logoutButton);
    }

    async isDisplayed() {
        return this.page.url().includes('/dashboard');
    }
}
```

Test lúc này ngắn gọn hơn nhiều:

```ts
test('Login test', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.navigate();
    await loginPage.login('admin', 'password123');
    expect(await loginPage.isDisplayed()).toBeTruthy();
});
```

### Tiêu chuẩn của POM

**Không có một chuẩn chung nào cho POM.** Cách viết tùy thuộc vào:
Framework · Ngôn ngữ · Author · Sở thích · Kinh nghiệm.

Một số quy ước thường gặp:
- Mỗi page (hoặc component lớn) là một class, đặt trong thư mục `pages/`
- Tên class kết thúc bằng `Page`, ví dụ `LoginPage`, `DashboardPage`
- Tên method bắt đầu bằng động từ: `fill…`, `click…`, `get…`, `navigate…`
- Để phần **assertion (`expect`) ở file test**, page class chỉ làm nhiệm vụ thao tác và lấy dữ liệu

---

## 6. Refactor test với POM + `test.step`

Ví dụ trong bài: [08-refactor.spec.ts](08-refactor.spec.ts)

```ts
import { test } from '@playwright/test';
import { MyLoginPage } from './05-pom';   // không cần đuôi .ts (file gốc đang ghi './05-POM', xem mục 8)

test('Login sucess', async ({ page }) => {
    const loginPage = new MyLoginPage(page);   // 1. tạo page object, truyền page vào

    await test.step('go to Login page', async () => {
        await loginPage.page.goto('https://pw-practice-dev.playwrightvn.com/wp-admin');
    });

    await test.step('fill username', async () => {
        // Trước: await page.locator("//input[@id='user_login']").fill('...');
        await loginPage.fillUsername('betterbytes.academy.admin');
    });

    await test.step('fill password', async () => {
        await loginPage.fillPassword('StrongPass@BetterBytesAcademy');
    });

    await test.step('click login button', async () => {
        await loginPage.loginButton();
    });
});
```

**Các bước refactor:**
1. Gom các locator đang viết trực tiếp trong test thành **property** của class
2. Gom các thao tác thành **method** (động từ + đối tượng)
3. Trong test: `new MyLoginPage(page)` rồi gọi method
4. Dùng `test.step('tên bước', async () => {...})` để report hiển thị từng bước rõ ràng


## 7. Cheat sheet lệnh

| Mục đích | Lệnh |
|---|---|
| Cài TypeScript | `npm install -D typescript` |
| Biên dịch TS sang JS | `npx tsc <file>.ts` |
| Chạy file JS | `node <file>.js` |
| Chạy trực tiếp file TS | `npx tsx <file>.ts` |
| Chạy test Playwright | `npx playwright test [file]` |
| Xem report | `npx playwright show-report` |

| Cú pháp TS | Ví dụ |
|---|---|
| Khai báo kiểu biến | `const name: string = "An";` |
| Kiểu tham số + kiểu trả về | `function sum(a: number, b: number): number` |
| Type alias | `type User = { name: string };` |
| Interface | `interface User { name: string }` |
| Union | `type Status = "active" \| "inactive";` |
| Class con | `class B extends A { constructor() { super(); } }` |
| Export / Import | `export class X {}` → `import { X } from './file';` |
