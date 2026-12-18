# Tổng hợp kiến thức bài 9
## Merge
- fast forward merge: merge 1 nhánh vào nhánh chính khi chưa có sự thay đổi lịch sử nào, merge trơn tru, không xảy ra conflict
- three way merge:
khi merge có tạo ra commit merge: xảy ra khi merge 1 branch vào branch chính, mà lịch sử của 2 branch này đã có sự khác nhau  
``` git merge <ten nhanh cần merge> ```

## Rebase

``` git rebase <ten nhanh cần rebase> ```
>> ý nghĩa: update nội dung nhánh hiện tại từ nội dung nhánh mong muốn (nhánh main) trước khi thực hiện merge (vào nhánh main)

## Squash
- để squash 1 số commit gần nhau thành 1 commit cho gọn (vdu các lần commit của cùng 1 testcase)  
- ví dụ: squash 3 commit gần nhất
>> git rebase -i HEAD~3

## Conflict
- Xảy ra khi 2 người cùng sửa 1 file, sau đó merge vào với nhau

phần nằm giữa <<< HEAD và ==== là các nội dung ờ nhánh của mình  
phần mằm giữa ==== và >>> (<branch_name>) là nội dung nhánh muốn merge vào  

>> giải quyết bằng cách, edit file thành nội dung mong muốn cuối cùng (tự quyết định hoặc discuss bên ngoài), sau đó commit lại 

## CSS Selector
- css selector cú pháp ngắn gọn hơn, nhanh hơn xpath  

|Loại chọn| Cú pháp | Ví dụ| ý Nghĩa|
|-----|-----|----|-----|
|Thẻ|element| p{}| Chọn tất cả các thẻ `<p>`|
|Class|.class|.btn-submit{}|chọn tất cả phần tử có thuộc tính class="btn-submit
|ID|#id|#username{}|Chọn duy nhất phần tử có id="username"
|Descendent|<thẻ gốc> <thẻ hậu duệ muốn tìm>|div p| Chọn tất cả thẻ `<p>` nằm trong thẻ `<div>`
|Child|<thẻ cha> > <thẻ con>|div > p|thẻ P là thẻ con của thẻ div, không chấp nhận thẻ cháu chắt


## Playwright selector
- ưu tiên dùng playwright selector > css selector > xpath  
ví dụ:  
- page.geyByRole()  
- page.getByText()  
    - luôn normalize space trước khi tìm kiếm
    - input với type là button & submit: sẽ luôn tìm theo value chứ không phải text content
- page.getByLabel()
    - Cho phép tìm phần tử có chứa 1 lable cụ thể
    - Nếu có 2 label match, có thể dùng first(), last(), nth(x) để chọn đúng field mong muốn  
- page.getByAltText(): dùng tìm kiếm phần tử dựa trên thuộc tính alt  
- page.getByPlaceholder()  
...