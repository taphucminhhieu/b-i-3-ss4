# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi           | Gọi tiếp | Giá trị trả về |
| ------------------- | ---------- | ------------------ |
| reverse_code("ABC") | ABC        | ABC                |
| reverse_code("BC")  | BC         | BC                 |
| reverse_code("AC")  | AC         | AC                 |

Cách sửa phần ghép: `    return reverse_code(code[1:]) + code[0]`

code [0] hiệntại nếu ở 'ABC' thì nó sẽ nằm tại vị trí A nên nếu muốn đảo ngược thì chỉ cần kéo code [0] ra sau code[1:] là được , code [1:] là lần 1  bắt đầu từ BC , lần 2 là C , lần 3 là không có gì để đảo ngược thì thì đảo code [0] về trước và cộng ngược lại thì sẽ là lần 1 từ C + không có gì , lần 2 là C + B , lần 3 là CB+ A thì là CBA đã được đảo ngược 

## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi | Ghi chú                                                                                                                                                                                                                                          |
| --------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1         | "7887" | IndexError: string index out of range  <br />là lỗi chỉ để đoạn 'code' == 1 làm cho những chuỗi rỗng là 0 không có đường trả về gây ra sai . Để sửa thì thay 'code' <= 1 cho những chuỗi rỗng có thể trả lại   |

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

- sau khi sửa code thì 'code' 121 mới hợp lệ do giờ mới cho phép những chuỗi rỗng có thể trả lại , còn không thì nó sẽ trả về indexErorr như vừa rồi do không chứa chấp những chuỗi rỗng
- nếu để so một mã lẻ khác thì sẽ là 12321 thì 2 chuỗi đầu và cuối 1 , 2 để bằng nhau , tiếp đến 3 cũng là chuỗi <= 1 nên trả về True , 2 cái true nên trả về True thôi

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

chỉ cần sửa lại <= 1 là có thể thêm '' , '11' , '12' vào và xét : với '' thì sẽ trả về true do đúng trường hợp chuỗi <=1 , '11' sẽ trả về True  do chuỗi <= 1 và  1 = 1 , 1+1 =2  ; còn '12' sẽ là False do 1+2 =3, 1 != 2

## 5. Ba câu hỏi kiểm tra sau khi sửa

câu 1  : trường hợp trả đung 0 : 

đúng rồi , hảm trả về chuỗi rỗng "" thì vẫn đúng do đã có <= 1 

câu 2 : Phần ghép ra kết quả lớn đúng 0:

đúng rồi , từ `return reverse_code(code[1:]) + code[0]` sau khi sửa nó cho phép đảo ngược lại sau đó cộng  code [0] làm chuỗi đảo ngc hoàn chỉnh 

câu 3: mỗi lần gọi có tiến về cs 0 : 

có , mỗi lần gọi `reverse_code(code[1:])` nó sẽ tiền từ ABC dần BC , C rồi thành ""

	

6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

nếu mã 5000 ký tự thì `reverse_code` là 5001 do k +1 lần gọi 

nếu mã 5000 ký tự thì is_symectric (k/2) + 1 lần

7.Ghi  4 bộ

đối xứng? True
11 đối xứng? True
12 đối xứng? False
121 đối xứng? True
7887 đối xứng? True
12321 đối xứng? True
MOMO đối xứng? False
A đối xứng? True
Mã rỗng đối xứng? True
