# Tổng hợp kiến thức bài 01 - Giới thiệu Playwright, kết nối và đưa code lên Git
### Playwritgh là gì?
- Được Microsoft tài trợ và phát triển
- Ra đời 31/01/2020
### Ưu điểm playwright
- Cross browser
- Cross flatform
- Auto-retry assertion giúp giảm flaky tests
- Report đầy đủ thông tin 
- Code gen
### Tại sao học playwright
- Dễ cài đặt
- Cú pháp đơn giản, dễ học
- Framework trending
### Các công cụ sẽ sử dụng trong buổi học
- NVM: Node version Manager: Quản lý các phiên bản nodejs
- git: quản lý source code
- github: chia sẻ code, làm việc nhóm
### Một số cấu hình mặc định để làm việc với git
- git config --global user.name "<ten>: tên hiển thị khi thực hiện 1 thay đổi trên git
- git config --global user.email "<email">: email hiển thị khi thực hiện 1 thay đổi trên git
- git config --global init.defaultBranch main: khởi tạo nhánh mặc định :main
### VS Code
- Là công cụ để viết code
- Cài playwright extension
- Sử dụng terminal mặc định là Git bash để tránh các lỗi vặt
### Kết nối github - Tạo SSH key
- id_rsa: private key 
- id_rsa.pub: public key
- Tạo SSH key:     
    ssh-keygen -t rsa -b 4096 -C "ntcduyen@gmail.com"
- Lấy nội dung ssh key 
    cat ~/.ssh/id_rsa.pub
- Khởi tạo dự án playwright
    npm init playwright@latest
### Đưa code lên git hub
    git init:  khởi tạo repo local

    git remote add origin <ssh_link_ofgit>: Tạo repo GitHub & liên kết tới repo local

    git add .: Thêm file vào staring area

    git commit -m “init project baitap01”: commit file

    git push origin main: push code lên git