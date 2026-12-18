# Clone, Push, Pull, Remote, Merge request & Class
### Clone
- Để clone 1 repo từ github về máy local        
        - git clone <link_repo>  
        - git clone <link_repo> <tên_mới>: clone về & lưu vói tên mới  
        ``` Đứng tại folder nào thực hiện clone --> lưu repo tại folder đó```  
        - Repo có 2 loại: public & private (private phải được add vào mới nhìn thấy/clone về được)
         
### Remote
- danh sách các repository được lưu trữ ở máy chủ từ xa
- Remote được định danh bắng 1 tên ngắn gọn và liên kết với 1 URL (repository)  
   ` vdu: git remote add personal git@github.com:git-duyen/k18-practice-personal.git`     
    ==> remote tên personal - liên kết với repo k18-practice-personal
### Push
- git push <tên_remote> <tên_nhánh>  
    push code từ nhánh <tên_nhánh> lên remote <tên_remote>  
    `vdu: git push origin main`
### Pull
- git pull <tên_remote> <tên_nhánh>  
=> lấy code từ branch <ten_nhánh> từ remote <tên_remote> về merge vào nhánh đang đứng trên máy local  
`vdu: git pull origin main`

### Stash : lưu lại phần thay đổi, để lấy lại khi cần
- git stash: lưu lại những thay đổi mới đang làm trên nhánh hiện tại vào bộ nhớ, sau khi lưu ẩn những file thay đổi đi
- git stash pop: lấy ra những thay đổi đã lưu trước đó
- git stash save: lưu lai thay đổi của file đang được git theo dõi
    git stash save "thay đổi lesson 03" ==> đặt tên gợi nhớ
- git stash -u: lưu lại fiel mới tinh, chưa commit lên git
- git stash list: list ra danh sách các lần lưu  
    - git stash pop <name> để lấy ra đúng dữ liệu của lần lưu trước đó  
``` mỗi lần gõ git stash => git tạo ra 1 vùng nhớ để lưu các thay đổi ```

### Tạo pull request
- Cho phép merge code từ 1 nhánh sang nhánh còn lại  
``` Tip: lúc tạo pull request: đặt tiêu đề pull request & mô tả rõ ràng, chọn người reviewer ```
    - Sau khi thực hiện fix theo các comment, vào 'resolve conversation' tại comment của người reviewer  
    - comment không cần fix thì chỉ cần vào comment trả lời lại
    - Nếu mình là người reviewer thì có thể vào để lại comment trên từng bản merge của người tạo merge request

### git convention
- Chú ý tạo nhánh tuân thủ nguyên tắc chung: feat/fix/chore/confg  
`vdu: feat/duyen_lesson_06`

### Class
- Class là gì?   
        - Class là một "bản thiết kế" (blueprint) để tạo ra các object có cùng đặc điểm (thuộc tính) và hành vi (phương thức).    
        - Class giống như bản vẽ thiết kế một chiếc xe hơi.
        Object (đối tượng) là chiếc xe thực tế được sản xuất từ bản vẽ đó.  


        → Từ 1 class, có thể tạo ra nhiều object khác nhau (khác giá trị thuộc tính) nhưng cùng cấu trúc.
- lợi ích khi dùng Class  
        - Code ngắn gọn, không lặp lại.  
        - Dễ bảo trì và mở rộng.  
        - Tổ chức code rõ ràng hơn.  

- Các thành phần chính

| Thành phần | Vai trò |
|---|---|
| **Constructor** | Hàm đặc biệt chạy khi tạo object mới (`new`), dùng để khởi tạo giá trị ban đầu |
| **Thuộc tính (property)** | Lưu trữ dữ liệu của object, truy cập qua `this.tênThuộcTính` |
| **Phương thức (method)** | Định nghĩa hành vi của object, là các function khai báo bên trong class |
```js
Ví dụ:
 class Students {
    name;
    role;

    constructor(name, role) {
        this.name = name;
        this.role = role;
    }
};

const duyenNguyen = new Students("Duyen Nguyen", "Staff");
console.log(duyenNguyen);
```