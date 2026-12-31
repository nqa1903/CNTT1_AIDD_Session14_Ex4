# Bài 4: Ghi chú test bao quanh src/pricing.js

- Họ tên: Anh
- Lớp: ...

Mức AI: AI-0 (tự hỏi mã bằng `node -e`, tự viết test, không hỏi agent).

## Điều README nói và điều mã làm

Mỗi dòng một điều của bảng giá trong `README.md` em đã thử. Cột "Lệnh" ghi lệnh `node -e` đã chạy (trong dấu backtick). Cột cuối ghi `Khớp` hoặc `Chỗ lạ`.

| Điều trong README | Lệnh | Mã trả về | Khớp hay Chỗ lạ |
|---|---|---|---|
| Giặt sấy 15.000đ/kg, tối thiểu 3 kg | `node -e "console.log(require('./src/pricing').calculatePrice({service:'wash_dry',kg:3.5}))"` | 53000 | Khớp |
| Giặt ủi 25.000đ/kg, tối thiểu 3 kg | `node -e "console.log(require('./src/pricing').calculatePrice({service:'wash_iron',kg:3.5}))"` | 88000 | Khớp |
| Ủi 12.000đ/kg, tối thiểu 2 kg, gấp cộng 30% | `node -e "console.log(require('./src/pricing').calculatePrice({service:'iron',kg:4,rush:true}))"` | 62000 | Khớp |
| Giặt khô 60.000đ/món | `node -e "console.log(require('./src/pricing').calculatePrice({service:'dry_clean',item_count:3}))"` | 180000 | Khớp |
| Cân làm tròn lên 0,5 kg | `node -e "console.log(require('./src/pricing').calculatePrice({service:'wash_dry',kg:3.1}))"` | 53000 (tính như 3,5 kg) | Khớp |
| Gấp trong ngày cộng 50% (dịch vụ khác ủi) | `node -e "console.log(require('./src/pricing').calculatePrice({service:'wash_dry',kg:4,rush:true}))"` | 90000 | Khớp |
| Thành viên giảm 10% cho đơn "từ 5 kg" | `node -e "console.log(require('./src/pricing').invoiceLine({service:'wash_dry',kg:5,member:true}))"` | 'Giặt sấy 5 kg x 15.000đ = 75.000đ' (không có dòng giảm) | Chỗ lạ |

## Kết quả

- Tệp test bao quanh, số test: test/pricing-characterization.test.js, 7 test (đủ 4 dịch vụ, mức tối thiểu, làm tròn 0,5 kg, gấp, thành viên, dòng hóa đơn, dịch vụ không rõ)
- Chỗ lạ đã ghi lại (chưa sửa), test nào ghi: Mã so sánh `k > 5` (và `m > 5`) nên đúng mép 5 kg / 5 món KHÔNG được giảm 10%, dù README đọc như "từ 5 kg" là được giảm. Ghi ở test "bao quanh: thành viên đúng 5 kg / đúng 5 món không được giảm (chỗ lạ, ghi lại, chưa sửa)".
- Kết quả lệnh broken (bản sai nào đỏ, bản nào xanh): cả 3 bản đều đỏ — broken_1_member_from_5.js đỏ ở test chỗ lạ; broken_2_round_up.js và broken_3_iron_rush_50.js đều đỏ ở test "gấp trong ngày - ủi cộng khác tỉ lệ với dịch vụ khác". Bắt được 3/3 bản sai.
