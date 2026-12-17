# Brief – Bố trí mặt bằng văn phòng SHAMC, căn 146 m², tầng 12, số 127 Lò Đúc (Hà Nội)

Gói này dùng để chuyển sang một phiên làm việc khác và làm tiếp. Bản vẽ hiện tại khách **chưa hài lòng**. Mục 6 ghi toàn bộ góp ý của khách để không lặp lại lỗi cũ.

## 1. Tài liệu đầu vào (`input/`)

| File | Nội dung |
|---|---|
| `mat-bang-tang-12.jpg` | Mặt bằng tầng 12 (bản vẽ CAD chụp lại). Căn thuê là căn **S = 146 M2** ở góc trên bên trái. |
| `ban-do-huong.jpg` | Ảnh Google Maps tòa Vinafor, khách tự vẽ hướng (B = Bắc, N = Nam, Đ = Đông, T = Tây). |
| `clip-hien-trang.mov` | Clip quay hiện trạng căn hộ, dài khoảng 60 giây. |
| `frames/giay-XX.jpg` | Ảnh cắt từ clip tại các giây 1–56. |

## 2. Hiện trạng căn 146 m² (đọc từ bản vẽ và clip)

- **Kích thước thông thủy ước tính: 15,3 m × 9,55 m ≈ 146 m².** Số đo lấy theo tỉ lệ bản vẽ: đoạn ghi 8200 dài khoảng 203 px, tức khoảng 24,7 px/m. **Chưa đo tại chỗ.**
- **Mặt trên bản vẽ** là mặt dài có cửa sổ. Theo khách, cửa sổ nhìn ra hướng **Đông Nam**, view thoáng (thấy cây xanh và các khối nhà mái ngói đỏ).
- **Mặt trái** là đầu hồi, cũng có cửa sổ. Hướng này là suy ra, khoảng Đông Bắc.
- **Mặt phải** là tường lõi (thang bộ, thang máy), không có cửa sổ.
- **Mặt dưới** là hành lang chung. **Cửa vào là cửa 2 cánh**, cách mép trái khoảng 10,6–12,2 m. WC chung nằm ở lõi giữa tầng.
- **Cột** (khoảng 600 × 600) theo lưới khoảng 8,1 m:
  - Trên mặt cửa sổ: tại x ≈ 7,8–8,4 m.
  - Một cột giữa phòng: tại x ≈ 7,8–8,4 m, y ≈ 7,35–7,95 m (gốc tọa độ là góc trên trái, y tăng dần về phía hành lang).
  - Các cột góc, và cột tại y ≈ 7,35 m ở mặt đầu hồi và mặt lõi.
- **Hiện trạng trong clip:** trần thạch cao, đèn panel, sàn gạch bóng màu kem. Đã có một số vách kính cường lực (dán decal mờ) chia phòng: "Phòng SME", "Phòng họp lớn" và vài phòng nhỏ ở góc có cửa sổ. Có thể tận dụng vách nào trùng vị trí.

## 3. Yêu cầu của khách (bản mới nhất)

**Nhân sự: khoảng 20 người**

| Bộ phận | Số người | Yêu cầu chỗ ngồi |
|---|---|---|
| Giám đốc | 1 | Phòng riêng |
| Hành chính | 4 | |
| Kế toán | 3 | Khu riêng nhưng **không gian mở** (không làm phòng kín). Diện tích vừa đủ, không quá lớn. |
| Khai thác tài sản | 3–5 | |
| Bán tài sản | 5 | |
| Thủ tục | 3 | |

**Không có:** phòng Phó Giám đốc, sảnh lễ tân.

**Phải có:**
- Phòng Giám đốc có **hệ tủ và kệ trưng bày**.
- **Tủ riêng cho từng nhân viên** (locker và/hoặc hộc tủ).
- Phòng họp.
- **Kho:** đặt **phía trong, sát khu Kế toán**.
- **Pantry:** làm **không gian mở**, không đóng kín.
- **Khu tiếp khách:** không làm phòng họp nhỏ kín. Biến thành khu tiếp khách mở, **nối liền với pantry**.
- Pantry, kho và khu tiếp khách bố trí **cùng phía với Kế toán**.
- "Đẩy các phòng về giữa". Câu này chưa rõ nghĩa: phương án 3–4 hiểu là gom các phòng kín về tường lõi để phần giữa dành cho cụm bàn. **Nên hỏi lại khách.**

## 4. Phương án hiện tại (phương án 4, trong `phuong-an-4/`)

`index.html` là một trang HTML vẽ mặt bằng bằng SVG theo đơn vị mm, từ dữ liệu khai báo trong script:
- `rooms`: các phòng và khu.
- `seg`: tường và vách. Có `1` ở cuối là vách kính.
- `door`: cửa, gồm bản lề, góc đóng, góc mở và bán kính.
- `fu`, `dk`, `cluster`: đồ nội thất.

`anh-chup.png` là ảnh chụp trang. `chup-anh.js` là script chụp ảnh bằng Playwright, chạy bằng `node chup-anh.js <đường-dẫn-tuyệt-đối-index.html> out.png`.

Bố trí tóm tắt (gốc tọa độ ở góc trên trái, đơn vị mm):

| Khu | Vị trí x, y, rộng × sâu | Diện tích |
|---|---|---|
| P. Giám đốc (sofa, bàn GĐ, tủ hồ sơ + kệ trưng bày 3000 dài sau lưng ghế) | 0, 0, 4200 × 4600 | 19,3 m² |
| Phòng họp 10 chỗ (vách kính phía khu chung) | 0, 4600, 4200 × 4950 | 20,8 m² |
| Khu Kế toán mở, 3 bàn 1150 × 600, ngăn bằng tủ thấp 1,1 m | 11300, 0, 4000 × 2900 | 11,6 m² |
| Kho hồ sơ / server (kín, cửa mở ra lối đi) | 12800, 3000, 2500 × 2200 | 5,5 m² |
| Pantry + tiếp khách mở (quầy bếp dọc tường lõi, bàn đảo 4 ghế, sofa + 2 ghế bành gần cửa) | 12300, 5200, 3000 × 4350 | 13,1 m² |
| Khu làm việc chung (phần còn lại) | | ≈ 75,8 m² |

Trong khu làm việc chung có 3 cụm bàn 1400 × 700, mỗi bàn có hộc di động:
- Cụm 4 × 2 sát cửa sổ: Bán tài sản 5 + Thủ tục 3.
- Cụm 3 × 2: Khai thác tài sản 5 + 1 bàn dự phòng.
- Cụm 2 × 2: Hành chính 4.

Đồ dùng chung: tủ locker 24 ngăn dọc tường hành lang, tủ hồ sơ chung và máy in đặt cạnh cột giữa.

## 5. Các điểm còn mở hoặc cần kiểm tra

1. Đo lại kích thước thực tế, vị trí cột, bậu cửa sổ và cửa vào.
2. Xác nhận hướng: mặt dài là Đông Nam, đầu hồi là Đông Bắc.
3. Hỏi Ban quản lý tòa nhà về điểm đấu cấp/thoát nước cho pantry, quạt hút mùi, và tải WC chung cho 20 người.
4. Kho có server: cần điện riêng, điều hòa cục bộ, khóa cửa.
5. Đối chiếu miệng gió điều hòa, đầu báo cháy và sprinkler với vách mới.
6. Làm rõ ý "đẩy các phòng về giữa".

## 6. Lịch sử góp ý của khách (để không lặp lại)

| Phương án | Nội dung | Góp ý của khách |
|---|---|---|
| 1 | Có phòng Phó GĐ, sảnh lễ tân, phòng họp nhỏ, 14–16 chỗ | Không cần Phó GĐ, không cần lễ tân. Nhân sự 20 người, cơ cấu như mục 3. |
| 2 | Kế toán là phòng kín 15 m², pantry và kho ở giữa phía hành lang | Kế toán phải là không gian mở, diện tích quá lớn. Pantry, kho, phòng họp nhỏ phải cùng phía với Kế toán. "Đẩy các phòng về giữa". |
| 3 | Kế toán mở; tiếp khách, pantry, kho là 3 phòng kín xếp dọc tường lõi | Chưa có hệ tủ, kệ trưng bày phòng GĐ. Chưa có tủ riêng cho nhân viên. Pantry đóng kín, thiếu không gian mở. Kho phải ở phía trong, sát Kế toán. Pantry + tiếp khách phải mở và liền nhau. |
| 4 | Đã sửa theo các góp ý trên (bản hiện tại) | Khách vẫn **chưa hài lòng** với tổng thể và muốn chuyển sang làm tiếp ở nơi khác. |

## 7. Gợi ý cho bước tiếp theo

- Hỏi khách cụ thể chưa hài lòng ở điểm nào: bố cục tổng thể, thẩm mỹ, hay mức độ chi tiết của bản vẽ.
- Nếu cần bản vẽ kỹ thuật, xuất ra DXF hoặc DWG (dựng lại trong AutoCAD/SketchUp theo tọa độ ở mục 4) hoặc PDF khổ A3 có khung tên.
- Có thể làm 2–3 phương án song song để khách chọn, thay vì sửa dần một phương án.
- Có thể làm thêm phối cảnh 3D hoặc moodboard vật liệu nếu khách cần hình dung không gian.

## 8. Cập nhật: bản vẽ của bên thi công và phương án 5

**Đầu vào mới:** `input/ban-ve-thi-cong-BBC.jpg`. Đây là "Mặt bằng bố trí nội thất tầng 12" do bên thi công lập, tháng 12/2026.

**Kích thước theo bản vẽ thi công:**
- Tổng 15.140 × 10.090 (cạnh trái) / 9.960 (cạnh phải), tường 220. Thông thủy khoảng 14.700 × 9.650 / 9.520. Tường hành lang hơi xiên.
- Cửa vào 2 cánh nằm ở tường hành lang, cách mép trong bên trái 7.850 mm, rộng khoảng 1.900.
- Cột: một trụ ở mặt cửa sổ tại x 6.380–8.130; một cột góc phải tại x 14.190–14.700; một cột giữa phòng tại x 6.960–7.840, y 6.770–7.640 (tọa độ trong, gốc ở góc trên trái).
- Module bàn: cụm 2 × 3 bàn 1.200 × 600, cộng 2 bàn trưởng phòng 1.400 × 700 sát tường lõi. Có 3 cụm: Tổng hợp + Kế toán, MKT + Khai thác, Bán hàng. Tổng 24 chỗ.

**Khách góp ý bản của bên thi công:**
- Giám đốc ngồi nhìn vào trong nhà (hướng Tây Nam), không hợp hướng.
- Pantry + kho nằm ở góc trong, phải đi qua phòng Giám đốc mới vào được.

**Phương án 5** (`phuong-an-5/`):
- **Khu làm việc:** giữ nguyên module bàn của bên thi công.
- **Phòng Giám đốc:** 4.800 × 4.900. Giám đốc nhìn ra cửa sổ, hướng Đông Nam, lưng tựa hệ tủ và kệ trưng bày. Cửa phòng nằm chéo phía trước bên phải.
- **Phòng họp:** 4.800 × 4.650, 10 chỗ.
- **Kho:** 2.985 × 2.000, ở góc trên giữa, cửa mở ra khu làm việc cạnh cụm Tổng hợp + Kế toán.
- **Pantry + tiếp khách:** dải mở rộng 3.020 nối thẳng với cửa vào.
- **Locker:** dãy 24 ngăn, đồng thời làm vách ngăn giữa khu làm việc và sảnh khách.

**Còn chờ:**
- Năm sinh của Giám đốc để chốt hướng ngồi.
- Đo lại hiện trường, vì chuỗi kích thước bên phải trên bản vẽ thi công không khớp tổng.
- Xác nhận tường đầu hồi có cửa sổ hay không.

## 9. Phương án 6 (bản mới nhất, `phuong-an-6/`)

Khách góp ý phương án 5: pantry nằm ngay trước cửa phòng Giám đốc là không hợp lý. Phương án 6 làm lại phân khu, lấy cửa vào và hàng cột làm trục chia hai nửa.

**Nửa trái (phía đầu hồi), xếp từ trong ra ngoài:**
- Phòng Giám đốc 5.300 × 4.300 ở góc trên trái, góc chéo và xa cửa vào nhất. Giám đốc nhìn hướng Đông Nam, lưng tựa hệ tủ và kệ trưng bày. Cửa phòng nằm chéo phía trước bên phải.
- Kho 2.100 × 2.680 ở góc trong cùng, cửa mở vào khu Kế toán.
- Khu Kế toán mở 3.130 × 2.680, ngăn với pantry bằng tủ thấp 1,1 m.
- Pantry + tiếp khách là dải mở sát tường hành lang, cạnh cửa vào, cách cửa phòng Giám đốc khoảng 6 m và khuất sau khu Kế toán.

**Nửa phải (phía lõi):**
- Hai hàng cụm bàn 1.200 × 600 dưới dãy cửa sổ: Bán tài sản 5 + Thủ tục 3; Hành chính 4 + Khai thác tài sản 5 + 1 bàn dự phòng.
- Locker 24 ngăn và tủ hồ sơ chung dọc tường lõi.
- Phòng họp 4.800 × 3.520, 10 chỗ, ngay bên phải cửa vào.

**Đường đi của khách:** cửa vào → tiếp khách; hoặc cửa vào → phòng họp; hoặc lối riêng rộng khoảng 1,4 m dọc tường Kế toán và phòng Giám đốc → cửa phòng Giám đốc.

## 10. PHƯƠNG ÁN CHỐT (`phuong-an-chot/`)

**Thông tin mới từ khách:**
- Giám đốc nữ, sinh 12/12/1988, năm âm lịch Mậu Thìn, mệnh Đại Lâm Mộc, cung Chấn, Đông tứ mệnh.
  - Hướng tốt: Nam (Sinh Khí), Đông Nam (Diên Niên), Bắc (Thiên Y), Đông (Phục Vị).
  - Hướng xấu: Tây Nam, Tây Bắc, Đông Bắc, Tây.
- Pantry khô, không dùng nước.
- Cửa vào giữ nguyên.

**Bố trí** (tọa độ trong, mm):
- **Phòng Giám đốc** 10000–14700 × 0–4100. Phòng nằm ở cung Nam (Sinh Khí). Giám đốc nhìn hướng Đông Nam (Diên Niên), lưng tựa tủ kịch trần 3200. Cửa phòng ở y 600–1500 trên vách x 9950, nằm chéo phía trước bên trái Giám đốc.
- **Trục chính** x 8800–9900, đi thẳng từ cửa vào tới cửa phòng Giám đốc, dài khoảng 9 m.
- **Kế toán mở** 10000–12800 × 4200–7000. Ngăn với khu tiếp khách bằng vách kính mờ cao 1500.
- **Kho** 12900–14700 × 4200–7000, cửa mở vào khu Kế toán.
- **Tiếp khách + pantry khô** 10000–14700 × 7100–tường hành lang. Quầy cà phê, lò vi sóng và tủ lạnh dọc tường lõi.
- **Phòng họp** 0–4800 × 6000–tường hành lang. Bàn 3000 × 1200, 10 ghế.
- **Locker 24 ngăn** tại x 4900–5350, y 5900–8600.
- **3 dãy bàn** (bàn 1200 × 600) xếp vuông góc với mặt kính, mỗi dãy rộng 1200, khe giữa các dãy 1800:
  - Dãy 1, x 800–2000: Khai thác tài sản 5 + 1 bàn dự phòng.
  - Dãy 2, x 3800–5000: Bán tài sản 5 + 1 bàn dự phòng.
  - Dãy 3, x 6800–8000: Thủ tục 3 + Hành chính 4. Hành chính ngồi dọc trục chính để đón khách.
- **Cột giữa** được ốp làm mảng logo đón khách.

**Nguồn:** phương án do 3 trợ lý AI làm song song: một trợ lý phản biện phương án 6 (12 lỗi), một trợ lý phong thủy (kết quả cung Khôn sai công thức, đã sửa lại thành cung Chấn), một trợ lý kiến trúc dựng phương án A và B, kiểm tra va chạm bằng script, chọn phương án A.
