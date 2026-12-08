# Phân tích lỗi: số dư tiết kiệm online

## 1\. Chạy tay balance\_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
| --- | --- | --- |
| 1 | 10600000 | 10000000 |
| 2 | 11200000 | 10000000 |
| 3 | 11800000 | 10000000 |

Lãi mỗi năm luôn tính trên principal

Vì sao năm 1 vẫn đúng:đầu năm 1 số dư chính là số tiền gửi ban đầu, nên lãi trên số tiền gửi và lãi trên số dư đầu năm trùng nhau

## 2\. Phần ghép đúng

prev = balance\_after(principal, rate, years - 1)  
return prev + prev \* rate // 100

Kiểm tra: 10000000 -> 10600000 ->11236000 ->11910160 (đúng)

## 3\. years = 0 và cơ sở đúng

gọi tiếp balance\_after(principal, rate, -1), rồi -2, -3...

Sửa cơ sở thành if years == 0: return principal

## 4\. Chạy tay history(10000000, 6, 2)

Tầng 0 trả \[10000000\].

Tầng 1 trả về None: append sửa list tại chỗ nhưng trả về Nonereturn trả đúng giá trị đó

Tầng 2 gây AttributeError: nhận None từ tầng 1 rồi gọi None.append

## 5\. history sau khi sửa; số lời gọi

lich\_su = history(principal, rate, years - 1)

cuoi = lich\_su\[-1\]

lich\_su.append(cuoi + cuoi \* rate // 100)

return lich\_su

không gọi lại balance\_after

Nếu gọi lại balance\_after(k) ở mỗi tầng thì balance\_after(k) tốn k + 1 lời gọi

nếu chỉ cần n lời gọi thì lấy số dư đầu năm từ lich\_su\[-1\] như trên, không tính lại từ đầu

## 6\. Làm tròn từng năm và làm tròn ở cuối

Ngân hàng cắt phần lẻ ngay trong năm, nên phần lẻ đó không sinh lãi ở năm sau. Làm tròn một lần ở cuối thì phần lẻ vẫn tích lũy và sinh lãi, nên kết quả thường lớn hơn

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
| --- | --- | --- | --- | --- |
| 999 | 7% | 2 | 1142 | 1143 |