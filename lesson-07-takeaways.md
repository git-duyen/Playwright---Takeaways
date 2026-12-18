# Bài 07: DOM Relations & XPath Axes

## 1. Mối quan hệ giữa các node trong DOM


| Quan hệ | Nghĩa | Mô tả |
|---|---|---|
| `self` | chính nó | node hiện tại |
| `parent` | cha | node phía trên **trực tiếp** |
| `children` | con | các node phía dưới **trực tiếp** |
| `ancestor` | tổ tiên | cha, cha của cha, ... (mọi cấp phía trên) |
| `descendant` | hậu duệ | con, cháu, chắt... (mọi cấp phía dưới) |
| `sibling` | anh em | cùng cấp, cùng cha |
| `following` | theo sau | các node bên phải node hiện tại (**không tính con của node hiện tại**) |
| `preceding` | phía trước | các node bên trái node hiện tại (**trừ các node ancestor**) |
| `following-sibling` | anh em phía sau | = following ∩ sibling |
| `preceding-sibling` | anh em phía trước | = preceding ∩ sibling |

## 2. XPath Axes là gì?

**Axes** (phương thức trục) dùng để điều hướng/chọn node trong cây DOM dựa trên **mối quan hệ** giữa các node, thay vì chỉ dùng đường dẫn tuyệt đối/tương đối cứng nhắc.

Cú pháp chung:
```
//tag/relationship::tagname[@attr='value']
```

**9 axes chính** 
```
parent · child · ancestor · descendant · sibling
following · preceding · following-sibling · preceding-sibling
```
(2 axes bổ sung: `ancestor-or-self`, `descendant-or-self` )

> **Lưu ý:**
> - `following` **không lấy** con của node hiện tại.
> - `preceding` lấy các node bên trái, **trừ** các node ancestor.

## 3. Các kỹ thuật XPath bổ trợ

| Kỹ thuật | Cú pháp | Ý nghĩa |
|---|---|---|
| Wildcard | `//*` | khớp mọi loại thẻ (còn `//div` chỉ khớp thẻ div) |
| Thuộc tính | `//tag[@attr='value']` | truy cập attribute qua `@` |
| Text chính xác | `//element[text()='exact text']` | lấy text node trực tiếp của element |
| Chuẩn hóa khoảng trắng | `normalize-space(string)` | loại bỏ khoảng trắng thừa đầu/cuối/giữa text |
| Chứa chuỗi con | `//element[contains(@attr,'substring')]` hoặc `contains(text(),'substring')` | tìm element chứa 1 phần text/attribute, không cần khớp chính xác |
| AND | `//element[@cond1 and @cond2]` | tất cả điều kiện phải đúng |
| OR | `//element[@cond1 or @cond2]` | một trong các điều kiện đúng |

## 4. Cheatsheet nhanh

```
self                  → node hiện tại
parent / child        → 1 cấp trên / dưới
ancestor / descendant  → mọi cấp trên / dưới
sibling                → cùng cha, cùng cấp
following / preceding  → mọi node sau / trước trong document (loại trừ nhánh con/ancestor   tương ứng)
following-sibling      → anh em phía sau     (= following ∩ sibling)
preceding-sibling      → anh em phía trước   (= preceding ∩ sibling)
ancestor-or-self / descendant-or-self → thêm cả chính node hiện tại
```
