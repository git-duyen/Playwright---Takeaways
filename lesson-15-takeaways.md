# Lesson 15 – CI/CD, GitHub Actions & GitLab CI cho Playwright, Global setup & teardown

## 1. CI (Continuous Integration – Tích hợp liên tục)

### 1.1 Là gì?
- Là quy trình **tự động hoá việc tích hợp code** của nhiều người vào **một repository chính**, diễn ra **thường xuyên** (ít nhất vài lần mỗi ngày).
- Mỗi lần tích hợp (commit hoặc merge), hệ thống sẽ **tự động build** ứng dụng và **chạy test** để chắc chắn code mới **không làm hỏng code cũ**.
- Trọng tâm: **phát hiện lỗi sớm** và giữ codebase luôn **"healthy"** (không có lỗi).

### 1.2 Lợi ích của CI
- Giảm rủi ro
- Tăng tốc độ phát triển
- Cải thiện chất lượng
- Hỗ trợ làm việc nhóm (collaboration)

## 2. CD (Continuous Delivery – Chuyển giao liên tục)

### 2.1 Là gì?
- CD **mở rộng từ CI**: tự động hoá thêm bước **deploy code** lên môi trường **staging** hoặc **production** sau khi test pass.
- Mục tiêu: codebase luôn ở trạng thái **"deployable"** (có thể deploy bất cứ lúc nào).

### 2.2 Continuous Delivery khác Continuous Deployment thế nào?
| | Continuous **Delivery** | Continuous **Deployment** |
|---|---|---|
| Deploy lên production | Cần **phê duyệt thủ công** trước khi deploy | **Hoàn toàn tự động**, không cần duyệt |

### 2.3 Lợi ích của CD
- Release nhanh chóng
- Giảm downtime
- Tăng độ tin cậy
- Phù hợp với automation

## 3. Triển khai CI/CD cho Playwright

Hai cách phổ biến: **GitHub Actions** (repo trên GitHub) và **GitLab CI** (repo trên GitLab). Cả hai đều làm cùng các bước:

1. Cài dependencies: `npm ci`
2. Cài browser của Playwright: `npx playwright install --with-deps`
3. Chạy test: `npx playwright test`
4. Lưu lại **HTML report** (`playwright-report/`) làm artifact để tải về xem sau.

> `npm ci` khác `npm install`: cài **đúng phiên bản** trong `package-lock.json` và xoá `node_modules` cũ trước khi cài, nên kết quả ổn định hơn trên CI.

### 3.1 GitHub Actions
File: `.github/workflows/playwright.yml`

```yaml
name: K13 class tests
on:                                   # khi nào workflow chạy
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]
jobs:
  test:
    timeout-minutes: 60               # quá 60 phút thì huỷ job
    runs-on: ubuntu-latest            # máy ảo chạy job
    steps:
    - uses: actions/checkout@v4       # lấy code về
    - uses: actions/setup-node@v4     # cài Node.js
      with:
        node-version: lts/*
    - name: Install dependencies
      run: npm ci
    - name: Install Playwright Browsers
      run: npx playwright install --with-deps
    - name: Run Playwright tests
      run: npx playwright test
    - uses: actions/upload-artifact@v4   # upload report
      if: ${{ !cancelled() }}            # vẫn upload kể cả khi test fail (chỉ bỏ qua khi job bị huỷ)
      with:
        name: playwright-report
        path: playwright-report/
        retention-days: 30               # giữ report 30 ngày
```

Ghi nhớ:
- `on`: **sự kiện kích hoạt** workflow (push / pull request vào nhánh `main`, `master`).
- `uses`: dùng **action có sẵn** của GitHub; `run`: chạy **lệnh terminal**.
- `if: ${{ !cancelled() }}`: không có dòng này thì test fail sẽ **không upload report**, đúng lúc cần report nhất.

### 3.2 GitLab CI
File: `.gitlab-ci.yml` (đặt ở thư mục gốc repo)

```yaml
stages:                 # danh sách stage và thứ tự chạy
  - test

test-playwright:        # tên job, chạy trong stage test
  image: mcr.microsoft.com/playwright   # Docker image có sẵn Playwright + browser
  stage: test
  script:
    - npm ci
    - npx playwright install --with-deps
    - npx playwright test
  artifacts:
    when: always        # luôn lưu artifact, kể cả khi test fail
    paths:
      - playwright-report/**
```

Ghi nhớ:
- `stages`: khai báo các giai đoạn (vd `build` → `test` → `deploy`); stage sau chỉ chạy khi stage trước **thành công**.
- `image`: dùng image `mcr.microsoft.com/playwright` để có sẵn môi trường chạy Playwright.
- `artifacts.when: always`: tương đương `if: !cancelled()` bên GitHub, luôn giữ report.

### 3.3 Config Playwright liên quan đến CI
Trong `playwright.config.ts`, biến môi trường `CI` được các hệ thống CI tự set, dùng để chạy khác nhau giữa local và CI:

```ts
forbidOnly: !!process.env.CI,          // trên CI: fail nếu lỡ để test.only
retries: process.env.CI ? 2 : 0,       // trên CI: retry 2 lần
workers: process.env.CI ? 1 : undefined, // trên CI: chạy tuần tự 1 worker
reporter: 'html',
```

## 4. Global setup & global teardown (dùng project dependency)

### 4.1 Là gì?
- **Global setup**: chạy **1 lần trước toàn bộ test** (vd: khởi tạo data, đăng nhập lưu storage state...).
- **Global teardown**: chạy **1 lần sau khi toàn bộ test xong** (vd: xoá data, dọn tài nguyên).
- Cách khuyến nghị: khai báo setup/teardown thành các **project** riêng và nối với nhau bằng `dependencies` và `teardown`.

### 4.2 Cấu hình trong `playwright.config.ts`
```ts
projects: [
  {
    name: 'duyen setup',
    testMatch: /global\.setup\.ts/,   // chỉ chạy file global.setup.ts
    teardown: 'duyen teardown',       // xong hết thì chạy project teardown
  },
  {
    name: 'duyen teardown',
    testMatch: /global\.teardown\.ts/,
  },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'] },
    dependencies: ['duyen setup'],    // phải chạy setup trước khi chạy chromium
  },
],
```

Thứ tự chạy: **`duyen setup` → các test của `chromium` → `duyen teardown`**

Ghi nhớ:
- `dependencies` đặt ở **project test** (chromium), trỏ tới **project setup**.
- `teardown` đặt ở **project setup**, trỏ tới **project teardown** (không đặt ở project test).
- `testMatch` dùng **regex**, nhớ escape dấu chấm: `/global\.setup\.ts/`.
- Nếu setup **fail** thì các test phụ thuộc sẽ **bị bỏ qua (skip)**.
- Ưu điểm so với `globalSetup` kiểu cũ: setup/teardown hiện trong **HTML report**, có **trace**, dùng được **fixture** (`page`, `request`...).

### 4.3 Bài tập
Yêu cầu:
- File global setup in ra: `From global setup - initialize project`
- File global teardown in ra: `From global teardown - removing resources`

File setup: [../setup/global.setup.ts](../setup/global.setup.ts)
```ts
import { test } from '@playwright/test';

test('global setup', async () => {
    console.log('From global setup - initialize project');
});
```

File teardown: [../setup/global.teardown.ts](../setup/global.teardown.ts)
```ts
import { test } from '@playwright/test';

test('global teardown', async () => {
    console.log('From global teardown - removing resources');
});
```

File test thường: [global-test.spec.ts](global-test.spec.ts)
```ts
import { test } from '@playwright/test';

test('global test', async () => {
    console.log('global test');
});
```

Chạy:
```bash
npx playwright test tests/students-submission/duyen-nguyen/lesson-15 --project=chromium
```
Kết quả log theo thứ tự: setup → `global test` → teardown.
