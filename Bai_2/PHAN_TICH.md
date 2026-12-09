# Phân tích lỗi: mã giới thiệu bạn bè

## 1. Chạy tay valid_chars("@B") và valid_chars("A@")

| Lời gọi | Chuỗi | Giá trị trả về |
|---|---|---|
| 1 | "@B" | True|
| 2 | "B" | True|

| 1 | "A@" | True|

Hàm hiện tại đang kiểm tra: có ít nhất 1 ký tự đúng thay vì tất cả ký tự đều đúng 

Phần ghép đúng: thay or bằng and là có thể đúng 

## 2. Cơ sở của valid_chars

trả về true có đúng vì chuỗi rỗng không chứa bất kỳ ký tự cấm nào, nếu trả về fale thì có lẽ tất cả các mã sẽ đều false vì khi tầng cuối trả về false thì true and true .... and flase sẽ luôn flase

## 3. Chạy tay count_digit_chars("MOMO100")

tầng 1: chạy count_digit_chars("MOMO100") xét M không thuộc 123456789 chạy tiếp count_digit_chars("OMO100") 
tầng 2: chạy count_digit_chars("OMO100") xét O không thuộc 123456789 chạy tiếp count_digit_chars("MO100")
tầng 3: chạy count_digit_chars("MO100") xét M không thuộc 123456789 chạy tiếp count_digit_chars("O100")
tầng 4: chạy count_digit_chars("O100") xét O không thuộc 123456789 chạy tiếp count_digit_chars("100")
tầng 5: chạy count_digit_chars("100") xét 1 thuộc 123456789 chạy 1 + count_digit_chars("00")
tầng 6: chạy count_digit_chars("00") xét 0 không thuộc 123456789 chạy tiếp count_digit_chars("0")
tầng 7: chạy count_digit_chars("0") xét 0 không thuộc 123456789 chạy tiếp count_digit_chars("")
tầng 8: chạy count_digit_chars("") trả về 0

sau khi chạy hết chỉ có 1 trường hợp là 1 nằm trong 123456789 nên đáp án cuối cùng chỉ có 1 

chỉ cần sửa in 123456789 thành in DIGITS

## 4. Điều kiện độ dài; độ dài biên

điều kiện độ dài đang để > 6  sẽ bị thiếu mất khi độ dài có 6 nên sửa thành >= 6

độ dài biên để test là 5 6 10 11

## 5. is_valid_code("") và thứ tự điều kiện

báo lỗi IndexError vì trong dãy điều kiện and thì chương trình sẽ duyệt từ phải sang trái nếu gặp 1 cái and thì sẽ dừng luôn vì gặp dk > 6 trả về false thì các dk sau sẽ không được chạy tới 
khi đổi điều kiện code[0] in LETTERS lên trước thì khi gặp chuỗi rỗng sẽ bị lỗi ngay 

## 6. Bảng thử

| Mã | Mã hiện tại | Mong đợi | Quy định liên quan |
|---|---|---|---|
| 'MOMO2024' | hợp lệ | hợp lệ | đạt đủ cả 4 quy định |
| 'MOMO@24' | hợp lệ | không hợp lệ | quy định 3: chỉ gồm chữ in hoa a-z và số 0-9, chứa @ |
| 'MOMO10'| không hợp lệ | hợp lệ | quy định 1: dài từ 6 đến 10 ký tự, biên dưới = 6 |
| 'AB1234' | không hợp lệ | hợp lệ | quy định 1: dài từ 6 đến 10 ký tự, biên dưới = 6 |
| 'MOMO100' | không hợp lệ | hợp lệ | quy định 4: có ít nhất 2 chữ số, có 3 chữ số gồm số 0 |
| '1MOMO23' | không hợp lệ | không hợp lệ | quy định 2: bắt đầu bằng chữ in hoa a-z, bắt đầu bằng 1 |
| 'MOMOVN' | không hợp lệ | không hợp lệ | quy định 4: có ít nhất 2 chữ số, có 0 chữ số |
| '' | không hợp lệ | không hợp lệ | quy định 1: dài từ 6 đến 10 ký tự, độ dài = 0 |
| 'MO123' | không hợp lệ | không hợp lệ | quy định 1: dài từ 6 đến 10 ký tự, biên ngoài = 5 |
| 'MOMO12' | không hợp lệ | hợp lệ | quy định 1: dài từ 6 đến 10 ký tự, biên dưới = 6 |
| 'MOMO123456' | hợp lệ | hợp lệ | quy định 1: dài từ 6 đến 10 ký tự, biên trên = 10 |
| 'MOMO1234567' | không hợp lệ | không hợp lệ | quy định 1: dài từ 6 đến 10 ký tự, biên ngoài = 11 |
