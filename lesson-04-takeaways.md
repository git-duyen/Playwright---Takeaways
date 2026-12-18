# Tổng hợp kiến thức bài 04
### Phạm vi của biến
- Block scope: trong phạm vi 1 khối, biến được khai báo trong cặp ngoặc nhọn  
    `Note: riêng var không bị giới hạn trong cặp ngoặc nhọn`
- Function scope
- Toàn cục
## Các cú pháp nền tảng trong javascript
### break
Dùng `break` để thoát vòng lặp `for` ngay khi tìm thấy điều kiện thỏa mãn đầu tiên trong mảng.

### continue
Dùng `continue` để bỏ qua các phần tử không thỏa điều kiện và tiếp tục vòng lặp.

### Điều kiện
Cấu trúc rẽ nhánh `if / else if / else` để phân loại kết quả theo 1 điều kiện nhất định

### ternary operator
Toán tử ba ngôi `condition ? valueIfTrue : valueIfFalse` — cách viết gọn cho if-else đơn giản (vd: kiểm tra tuổi).
> const age = 20;  
let xepHang = age > 18 ? "nguoi lon" : "tre em";  
console.log(xepHang);
### Vòng lập nâng cao: for in
Dùng `for...in` để duyệt qua các **thuộc tính** của một object.

### for each
Dùng `for each` để thực thi 1 function cho mỗi phần tử của mảng  
`Note: không thể dùng break/continue`

## Javascript Utils function
### trim
Các hàm xử lý khoảng trắng của chuỗi:
- `trim()` — xóa khoảng trắng đầu và cuối
- `trimStart()` — xóa khoảng trắng đầu
- `trimEnd()` — xóa khoảng trắng cuối

### toUpperCase/toLowerCase
Chuyển đổi chữ hoa/thường: `toUpperCase()`, `toLocaleLowerCase()`.

### includes
`String.includes(substring)` — kiểm tra chuỗi có chứa substring không (phân biệt hoa/thường).

### split
`String.split(" ")` — tách chuỗi thành mảng theo ký tự phân cách (ở đây là dấu cách).

### replace
`String.replace(oldValue, newValue)` — thay thế chuỗi con bằng 1 chuỗi con khác.

### String Util
Các phương thức thao tác mảng:
- `push(x)` — thêm phần tử vào cuối mảng
- `unshift(x)` — thêm phần tử vào đầu mảng
- `splice(<vị trí>, <số phần tử cần xóa, <phần tử cần thêm vào)` — xóa/chèn phần tử tại vị trí bất kỳ
- `pop()` — xóa phần tử cuối
- `shift()` — xóa phần tử đầu
- `find(callback)` — trả về phần tử đầu tiên thỏa điều kiện  
    > const numbers = [5, 10, 15, 58, 96];  
      let first = numbers.find(numb => numb > 50);  
      console.log(first);

- `map(callback)` — trả về mảng mới sau khi biến đổi từng phần tử
    > const numbers = [5, 10, 15, 58, 96];  
      let double = numbers.map(numb => numb * 2);  
      console.log(double);
- `Sort` - Sắp xếp mảng
    > sort((a,b) => a - b)  
    -   So sánh từng cặp phần tử a và b  
        * Trả về số âm: a đứng trước b  
        * Trả vế số dương: b đứng trước a
        * Trả về 0: giữ nguyên thứ tự