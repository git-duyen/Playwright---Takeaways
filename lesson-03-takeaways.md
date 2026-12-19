# Tổng hợp kiến thức bài 03
## Cách revert file trong git
- **git restore -staged <file_name>**: chuyển file từ vùng staging area về working directory
- **git reset HEAD~<số commit>**: Chuyển file từ repository về working directory (tương ứng số commit mới nhất được commit lên)
## Kiến thức về nhánh trong git
- **git branch <branch_name>**: tạo 1 nhánh mới
- **git branch**: check xem trong folder project hiện tại có bao nhiêu branch, branch nào đang là nhánh chính (có dấu sao ở đầu)
- **git branch d <branch_name>**: xóa branch được chỉ định
    - Phải đang đứng khác nhánh bị xóa
- **git checkout <branch_name>**: chuyển branch thành nhánh chính
    - Đang đứng ở nhánh nào commit file, thì file chỉ tồn tại trong nhánh đó
- **git checkout -b <branch_name>**: vừa tạo branch, vùa đặt branch làm nhánh chính  

    ``` Chú ý: Luôn pull code về trước khi tạo nhánh mới ```
- **gitignore**: fill tên các file muốn bỏ ra sự quản lý của git vô file này  
    ``` dùng #nội dung commt trong file gitignore ```

## Một số convention phổ biến
- **snake_case**: duyen_nguyen >> tạm thời ko dùng
- **kebab-case**: duyen-nguyen >> dùng đặt tên file/ folder
- **camelCase**: duyenNguyen >> dùng cho biến/ hàm
- **PascalCase**: DuyenNguyen >> dùng cho class
- **UPPER_CASE**: DUYEN_NGUYEN >> tạm thời không dùng
## Học về object
```không được thay đổi giá trị của object ```  

- **Học cách lấy ra giá trị của 1 key trong object**  
    const myInfo = {  
        name: "Duyen",  
        age: 18,  
        codingClass:{  
            name: "PlayWright",  
            level: "Beginer"  
        }  
    }  
    console.log(myInfo.name); // Duyen  
    console.log(myInfo.codingClass.name) //Playwright  
    console.log(myInfo ["name"]); // Duyen  
    console.log(myInfo ["codingClass"] ["name"]) //Playwright  
## Học về mảng (Array)
- **Học cách lấy ra giá trị của 1 phần tử trong mảng**  
    const arr = [15, 16, 58, 95]  
    Console.log (arr[3]); //95  
    console.log(arr.lenght) // in ra độ dài của mảng, = 4
## Học về hàm
``` Trong trường hợp đoạn code được dùng đi dùng lại ```  
- **Học cách gọi hàm với giá trị biến được truyền vào:**    
    function tinhDienTich(dai, rong){  
        const dienTich = dai * rong;  
        console.log(`Dien tich hinh chu nhat (${dai} x ${rong}) = ${dienTich}`)  
    }  
    tinhDientich (10 , 5); //Dien tich hinh chu nhat (10 x 5) = 50  

- **Học lệnh return để trả về kết quả của hàm**  
        function tinhDienTich(dai, rong){  
        const dienTich = dai * rong;  
        return dienTich;   
    }  
    console.log(tinhDienTich(20,5)); //100
## Các hàm xử lý mảng (Array methods)
    const arr = [15, 16, 58, 95]  

- **map**: trả về mảng mới cùng số phần tử, mỗi phần tử được biến đổi; mảng gốc không đổi  
    arr.map(x => x * 2) // [30, 32, 116, 190]  
- **filter**: trả về mảng mới gồm tất cả phần tử thoả điều kiện (không có thì ra [])  
    arr.filter(x => x > 20) // [58, 95]  
- **find**: trả về phần tử đầu tiên thoả điều kiện rồi dừng; không có thì ra undefined  
    arr.find(x => x > 20) // 58  
- **reduce**: gộp các phần tử thành 1 giá trị duy nhất, nên truyền giá trị khởi tạo  
    arr.reduce((tong, x) => tong + x, 0) // 184  
- **some**: có ít nhất 1 phần tử thoả điều kiện không → true/false; gặp phần tử thoả là dừng  
    arr.some(x => x > 90) // true  
- **every**: tất cả phần tử có thoả điều kiện không → true/false; gặp phần tử không thoả là dừng  
    arr.every(x => x > 10) // true  
- **sort**: sắp xếp và làm thay đổi mảng gốc; mặc định so sánh dạng chuỗi nên mảng số dễ bị xếp sai  
    [10, 9, 1].sort() // [1, 10, 9] (sai)  
    [10, 9, 1].sort((a, b) => a - b) // [1, 9, 10] (tăng dần)  
    [10, 9, 1].sort((a, b) => b - a) // [10, 9, 1] (giảm dần)