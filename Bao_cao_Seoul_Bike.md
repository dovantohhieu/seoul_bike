# Dự báo nhu cầu thuê xe đạp công cộng

Đại học Công nghiệp Hà Nội, Trường Công nghệ Thông tin và Truyền thông

Học phần Phân tích dữ liệu lớn · Lớp **20261IT6077002** · Giảng viên hướng dẫn **ThS. Đỗ Mạnh Quang**.

Báo cáo bài tập lớn · Đề tài số 4 · Hà Nội, tháng 12 năm 2026

[Tải bản PDF 22 trang](https://raw.githubusercontent.com/dovantohhieu/seoul_bike/main/Bao_cao_Seoul_Bike.pdf) · [Mở notebook Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj)

## Tìm phần của từng thành viên

PDF có **22 trang** tính cả bìa. Mục lục, danh mục hình ảnh và danh mục bảng biểu ở trang 2–4 của tệp (số in i–iii). Mở đầu ở trang 5 (số in 1), Chương 1 ở trang 6–8 (số in 2–4), Chương 2 ở trang 9–21 (số in 5–17). Kết luận và tài liệu tham khảo ở trang 22 (số in 18).

| Thành viên | Phần trong báo cáo | Mục Colab | Trang in | Trang trong tệp PDF | Slide |
|---|---|---|---:|---:|---:|
| 1. Đỗ Văn Tô Hiệu | [2.1. Thu thập và làm sạch dữ liệu](#s21) | 1.1–1.3 | 5–7 | 9–11 | 3–4 |
| 2. Nguyễn Anh Tú | [2.2. Khảo sát, tạo đặc trưng và đo hiệu năng](#s22) | 2.1–2.3 | 7–11 | 11–15 | 5–9 |
| 3. Nguyễn Lâm Kha | [2.3. Xây dựng mốc cùng giờ hôm trước và cây hồi quy](#s23) | 3.1–3.2 | 11–13 | 15–17 | 10–13 |
| 4. Hồ Huy Tiến | [2.4. Kiểm định theo thời gian và đánh giá dự báo](#s24) | 4.1–4.2 | 13–17 | 17–21 | 14–18 |

Các trang 11, 15 và 17 trong tệp PDF là trang chuyển tiếp giữa hai phần.

## Mục lục

<details>
<summary>Xem mục lục và số trang trong bản in</summary>

| Mục trong báo cáo | Trang in |
|---|---:|
| [Danh mục hình ảnh](#figlist) | ii |
| [Danh mục bảng biểu](#tablist) | iii |
| [Mở đầu](#intro) | 1 |
| [Chương 1. Cơ sở lý thuyết](#part1) | 2 |
| [1.1. Dự báo một bước theo giờ](#s11) | 2 |
| [1.2. Dữ liệu sạch và đặc trưng trễ](#s12) | 2 |
| [1.3. Mốc cùng giờ hôm trước và cây hồi quy](#s13) | 2 |
| [1.4. Vai trò của Pandas và Spark](#s14) | 3 |
| [1.5. Kiểm định theo thời gian](#s15) | 3 |
| [1.6. Ý nghĩa của MAE, RMSE, MAPE và bias](#s16) | 3 |
| [Chương 2. Thực hiện bài tập lớn trên dữ liệu Seoul Bike](#part2) | 5 |
| [2.1. Thu thập và làm sạch dữ liệu](#s21) | 5 |
| [2.1.1. Thu thập dữ liệu và đọc bảng gốc](#raw) | 5 |
| [2.1.2. Chuẩn hóa và đối chiếu lịch giờ](#audit) | 5 |
| [2.1.3. Giữ giờ đóng cửa và xuất bảng sạch](#clean) | 6 |
| [2.2. Khảo sát, tạo đặc trưng và đo hiệu năng](#s22) | 7 |
| [2.2.1. Nhịp thuê xe theo thứ và giờ](#eda) | 7 |
| [2.2.2. So sánh bốn loại ngày](#hol) | 8 |
| [2.2.3. Tạo đầu vào cho giờ cần dự báo](#feat) | 9 |
| [2.2.4. So sánh thời gian tính trung bình theo giờ](#perf) | 10 |
| [2.3. Xây dựng hai cách dự báo](#s23) | 11 |
| [2.3.1. Thiết lập mốc và cây hồi quy](#pipeline) | 11 |
| [2.3.2. Theo một dự báo qua các nhánh của cây](#treepath) | 12 |
| [2.3.3. Huấn luyện và dự báo tháng 8](#handoff) | 13 |
| [2.4. Kiểm định và đánh giá kết quả](#s24) | 13 |
| [2.4.1. Chia tập theo tháng](#split) | 13 |
| [2.4.2. So sánh sai số qua bốn kỳ](#metrics) | 14 |
| [2.4.3. Diễn biến dự báo trong tuần cuối tháng 11](#week) | 15 |
| [2.4.4. Những giờ còn khó dự báo](#errors) | 16 |
| [2.4.5. Đối chiếu giờ có sai số cây lớn nhất](#case) | 16 |
| [Kết luận](#end) | 18 |
| [Tài liệu tham khảo](#refs) | 18 |

</details>

<a name="figlist"></a>

### Danh mục hình ảnh

<details>
<summary>Xem 9 mục</summary>

| Tên | Trang in |
|---|---:|
| [Hình 2.1. Lượt thuê theo giờ ngày 06/10/2018](#hinh-1) | 6 |
| [Hình 2.2. Lượt thuê trung bình theo thứ và giờ trong ngày](#hinh-2) | 7 |
| [Hình 2.3. Lượt thuê theo giờ của ngày thường và cuối tuần](#hinh-3) | 8 |
| [Hình 2.4. Lượt thuê trung bình theo giờ của bốn loại ngày](#hinh-4) | 8 |
| [Hình 2.5. So sánh bốn loại ngày trên cùng thang đo](#hinh-5) | 9 |
| [Sơ đồ 2.1. Các bước xử lý của cây hồi quy trong Spark ML](#hinh-6) | 11 |
| [Biểu đồ mức độ quan trọng của bốn đầu vào trong cây hồi quy](#hinh-7) | 13 |
| [Hình 2.6. Lượt thuê thực tế và hai dự báo từ 24 đến 30/11/2018](#hinh-8) | 15 |
| [Hình 2.7. MAE của cây hồi quy theo giờ trong ngày](#hinh-9) | 16 |

</details>

<a name="tablist"></a>

### Danh mục bảng biểu

<details>
<summary>Xem 18 mục</summary>

| Tên | Trang in |
|---|---:|
| [Bảng 1.1. Cách hiểu một đặc trưng tại thời điểm dự báo](#bang-1) | 2 |
| [Bảng 1.2. Cách đọc sai số của dự báo](#bang-2) | 4 |
| [Bảng 2.1. Bốn cột được hiển thị khi đọc dữ liệu gốc](#bang-3) | 5 |
| [Bảng 2.2. Ba phép chuyển đổi trên dòng đầu tiên](#bang-4) | 5 |
| [Bảng 2.3. Bảy phép kiểm tra dữ liệu](#bang-5) | 6 |
| [Bảng 2.4. Trích ba dòng trong bảng sạch ngày 01/12/2017](#bang-6) | 7 |
| [Bảng 2.5. Ba dòng đầu đủ điều kiện ngày 01/12/2017](#bang-7) | 9 |
| [Bảng 2.6. Tạo lag_1 tại ranh giới đóng và mở cửa](#bang-8) | 10 |
| [Bảng 2.7. Thời gian trung vị của lần chạy notebook trên CPU](#bang-9) | 10 |
| [Bảng 2.8. Vector đầu vào của cây tại 0h ngày 01/08](#bang-10) | 11 |
| [Đối chiếu mô hình trên 744 giờ mở cửa tháng 8](#bang-11) | 12 |
| [Bảng 2.9. Đường đi của quan sát 0h ngày 01/08 trong cây hồi quy](#bang-12) | 12 |
| [Bảng 2.10. Năm dự báo đầu tiên của kỳ tháng 8, ngày 01/08/2018](#bang-13) | 13 |
| [Bảng 2.11. Bốn kỳ đánh giá theo thứ tự thời gian](#bang-14) | 14 |
| [Bảng 2.12. MAE và RMSE tính bằng lượt/giờ, MAPE tính bằng %](#bang-15) | 14 |
| [Bảng 2.13. Ba giờ đầu của tuần minh họa, ngày 24/11/2018](#bang-16) | 15 |
| [Bảng 2.14. Ba khung giờ có MAE cao nhất](#bang-17) | 16 |
| [Bảng 2.15. Lượt thuê và dự báo chiều 04/11/2018](#bang-18) | 17 |

</details>

<a name="intro"></a>

## MỞ ĐẦU

### Lý do chọn đề tài

Khi đồng hồ vừa chuyển sang 18 giờ, người vận hành hệ thống xe đạp công cộng ở Seoul cần ước lượng xem từ 18 giờ đến 19 giờ sẽ có bao nhiêu lượt thuê. Tổng lượt thuê của cả ngày ít giúp trả lời câu hỏi này vì người dân có thể tập trung thuê xe trong một vài khung giờ. Ngay cả khi xét cùng một giờ, nhịp thuê xe vào một ngày làm việc cũng có thể khác với ngày cuối tuần. Biết trước những thời điểm lượng thuê có khả năng tăng giúp người vận hành chủ động chuẩn bị xe.

Để dự báo cho giờ tới, có hai mốc để tham khảo. Số lượt thuê cùng giờ hôm qua cho biết mức sử dụng ở một thời điểm tương tự trong ngày. Số lượt của giờ vừa kết thúc lại cho biết mức sử dụng gần nhất. Nếu hôm qua là ngày nghỉ còn hôm nay là ngày làm việc, hai mốc này có thể gợi ra những dự báo rất khác nhau. Từ đó, nhóm chọn đề tài để kiểm tra xem việc kết hợp thông tin lịch với số lượt thuê giờ trước có giúp dự báo sát thực tế hơn hay không.

### Mục tiêu và phạm vi

Nhóm sử dụng bộ dữ liệu Seoul Bike Sharing Demand của UCI [1], gồm 8.760 mốc giờ liên tiếp từ ngày 01/12/2017 đến ngày 30/11/2018. Mỗi dòng cho biết số lượt thuê của toàn hệ thống trong một giờ, kèm thông tin về thời tiết, ngày lễ và trạng thái hoạt động. Đại lượng cần dự báo là tổng số lượt thuê trong giờ kế tiếp khi hệ thống mở cửa. Dữ liệu được tổng hợp cho cả thành phố nên kết quả chỉ cho biết mức sử dụng chung, chưa cho biết từng trạm cần bao nhiêu xe.

Khi hệ thống đóng cửa, số lượt thuê bằng 0 vì dịch vụ tạm ngừng. Con số đó không cho biết có bao nhiêu người muốn thuê xe vào giờ ấy. Nhóm vẫn giữ những giờ này trong chuỗi để mỗi dòng gắn đúng với giờ liền trước. Khi chấm dự báo, nhóm chỉ xét những giờ hệ thống mở cửa.

### Cách thực hiện và đánh giá

Sau khi kiểm tra dữ liệu, nhóm vẽ biểu đồ lượt thuê trung bình theo giờ để so sánh ngày thường, cuối tuần và ngày lễ. Nhóm dùng số lượt cùng giờ hôm trước làm mốc so sánh với cây hồi quy. Bốn đầu vào của cây gồm giờ trong ngày, cờ cuối tuần, cờ ngày lễ và số lượt thuê của giờ trước. Cả bốn đều có thể xác định khi bắt đầu giờ cần dự báo.

Nhóm kiểm định lần lượt trên các tháng 8, 9 và 10, rồi dành tháng 11/2018 cho lần kiểm tra cuối. Chẳng hạn, khi kiểm tra tháng 9, cây chỉ học từ các quan sát trước ngày 01/09. Sau mỗi giờ trong tháng, nhóm cập nhật số lượt vừa ghi nhận để dự báo cho giờ tiếp theo. Hai cách dự báo được chấm trên cùng các giờ bằng MAE, RMSE và MAPE. Để so sánh tốc độ xử lý, nhóm còn đo thời gian Pandas và Spark thực hiện cùng phép tính lượt thuê trung bình theo giờ trên các bảng có kích thước tăng dần. Dữ liệu nhân bản chỉ được dùng trong phép đo thời gian này.

<a name="part1"></a>

## CHƯƠNG 1. CƠ SỞ LÝ THUYẾT

<a name="s11"></a>

### 1.1. Dự báo một bước theo giờ

Chuỗi thời gian là tập hợp các quan sát được sắp theo thời điểm. Trong bài này, mỗi thời điểm t ứng với một giờ tại Seoul. Gọi y<sub>t</sub> là tổng số lượt thuê thực tế trong giờ t. Dự báo một bước là ước lượng y<sub>t</sub> ngay khi giờ t − 1 kết thúc. Vì hai giờ liên tiếp thường có liên hệ, thứ tự các dòng mang thông tin khi lập dự báo [2].

Chẳng hạn, ngay trước 18h, ta biết hôm nay là thứ mấy và số lượt từ 17h đến trước 18h. Số lượt của khoảng 18h–19h chỉ có sau khi giờ đó kết thúc. Đưa số này vào đầu vào khi huấn luyện hoặc đánh giá sẽ làm mô hình có thông tin mà người vận hành chưa thể biết lúc dự báo. Hiện tượng đó gọi là rò rỉ dữ liệu.

<a name="s12"></a>

### 1.2. Dữ liệu sạch và đặc trưng trễ

Với chuỗi theo giờ, dữ liệu sạch cần có đúng một bản ghi cho mỗi mốc giờ, đúng kiểu ngày và số, có trạng thái hoạt động rõ ràng. Một bản ghi đóng cửa với số lượt bằng 0 vẫn có ý nghĩa. Nếu xóa bản ghi này trước khi xét giờ liền trước, hai dòng nằm cạnh nhau có thể cách nhau vài giờ trên đồng hồ.

Đặc trưng là thông tin dùng để dự báo. Đặc trưng lịch như giờ trong ngày, cuối tuần và ngày lễ có thể xác định trước. Đặc trưng trễ lấy một quan sát đã xảy ra trong quá khứ. Hai độ trễ của bài được hiểu như sau.

<a name="bang-1"></a>

**Bảng 1.1. Cách hiểu một đặc trưng tại thời điểm dự báo**

| Ký hiệu | Khi dự báo cho 18h hôm nay |
| --- | --- |
| lag_1 = y(t − 1) | Lượt thuê ghi nhận trong giờ 17h hôm nay. |
| lag_24 = y(t − 24) | Lượt thuê ghi nhận trong giờ 18h hôm qua. |

Bảng dữ liệu sạch và bảng đầu vào của mô hình phục vụ hai mục đích khác nhau. Bảng sạch có thể giữ cả thời tiết để khảo sát. Bảng đầu vào chỉ chọn những cột phương pháp sử dụng và có thể biết vào lúc dự báo. Khi khảo sát nhịp thuê, ta có thể nhóm các quan sát theo cùng giờ, cùng loại ngày rồi lấy số lượt trung bình. Làm vậy giúp so sánh một giờ điển hình giữa hai nhóm dù số ngày quan sát khác nhau.

<a name="s13"></a>

### 1.3. Mốc cùng giờ hôm trước và cây hồi quy

##### Mốc cùng giờ hôm trước

Khi nhu cầu có nhịp lặp lại theo ngày, một cách dự báo đơn giản là lấy số lượt quan sát đúng 24 giờ trước. Nếu 18h hôm qua ghi nhận 900 lượt thì mốc này dự báo 900 lượt cho 18h hôm nay. Mốc phản ánh nhịp theo ngày nhưng dễ lệch khi hôm nay là ngày lễ còn hôm qua là ngày làm việc. Sai số của mốc cho biết mô hình học từ dữ liệu cải thiện được bao nhiêu [2].

*Dự báo của mốc cho giờ t = số lượt thực tế ở giờ t − 24.*

##### Cây hồi quy

Cây hồi quy ước lượng một đại lượng bằng số. Trong lúc học, cây lần lượt chia các quan sát thành những nhóm có số lượt thuê tương đối giống nhau. Một lần chia có thể dựa vào giờ trong ngày hoặc số lượt của giờ trước. Khi có một giờ mới, các đặc trưng của giờ đó quyết định nó đi theo nhánh nào. Ở cuối nhánh, giá trị trung bình của nhóm quan sát dùng để học trở thành dự báo [3].

Ví dụ minh họa, một lá có 20 giờ quan sát. Nếu 5 giờ có 180 lượt, 10 giờ có 220 lượt và 5 giờ có 260 lượt, dự báo tại lá là (5 × 180 + 10 × 220 + 5 × 260) / 20 = 220 lượt. Cây quá sâu có thể chia dữ liệu thành những nhóm rất nhỏ. Giới hạn độ sâu và số quan sát tối thiểu ở mỗi nút con giúp kiểm soát mức chi tiết của các phép chia.

<a name="s14"></a>

### 1.4. Vai trò của Pandas và Spark

Pandas xử lý dữ liệu dạng bảng trong bộ nhớ của một tiến trình Python. Spark chia dữ liệu thành các phần để thực thi tác vụ song song. Khi chạy trên một máy, Spark vẫn phải phân công và tổng hợp kết quả của các tác vụ. Vì vậy, cần đo trên cùng một phép tính và cùng quy mô để biết công cụ nào hoàn thành nhanh hơn trong điều kiện của bài.

Spark ML tổ chức các bước xử lý và huấn luyện thành một quy trình gọi là Pipeline. Trong đề tài, bước đầu ghép các cột số thành một vector, tức một dãy giá trị theo thứ tự cố định. Bước sau dùng vector đó để học cây hồi quy. Khi dự báo, dữ liệu mới phải được ghép theo cùng thứ tự [4].

<a name="s15"></a>

### 1.5. Kiểm định theo thời gian

Một phép kiểm định cần mô phỏng đúng lúc dự báo ngoài thực tế. Để kiểm tra tháng đang xét, mô hình chỉ được học từ các quan sát trước khi tháng ấy bắt đầu. Sang tháng kế tiếp, nhóm có thể bổ sung tháng vừa qua vào tập học. Cách dịch dần mốc đánh giá và mở rộng tập học giúp kiểm tra phương pháp trên nhiều giai đoạn. Tháng cuối được để riêng cho lần đánh giá cuối cùng [2].

<a name="s16"></a>

### 1.6. Ý nghĩa của MAE, RMSE, MAPE và bias

Đặt sai số e bằng dự báo trừ thực tế ở từng giờ. Sai số dương là dự báo thừa, sai số âm là dự báo thiếu. Khi so hai phương pháp, cần chấm đúng cùng các giờ. Bốn cách tổng hợp sau trả lời những câu hỏi khác nhau [2].

<a name="bang-2"></a>

**Bảng 1.2. Cách đọc sai số của dự báo**

| Chỉ số | Cách tính trên các giờ chấm | Câu hỏi trả lời |
| --- | --- | --- |
| MAE | Trung bình của \|e\|. | Mỗi giờ thường lệch bao nhiêu lượt? |
| RMSE | Căn bậc hai của trung bình e². | Sai số lớn ảnh hưởng đến mức nào? |
| MAPE | Trung bình của 100 × \|e\| / thực tế, xét các giờ có thực tế dương. | Sai số chiếm bao nhiêu phần trăm số lượt thực? |
| Bias | Trung bình của e, giữ nguyên dấu. | Mô hình có xu hướng dự báo thừa hay thiếu? |

##### Ví dụ tính bằng hai giờ

Giả sử thực tế lần lượt là 100 và 200 lượt, còn dự báo là 120 và 160. Sai số tương ứng bằng +20 và −40 lượt. MAE bằng (20 + 40) / 2 = 30 lượt/giờ. RMSE bằng căn bậc hai của (20² + 40²) / 2, xấp xỉ 31,62 lượt/giờ. Hai sai số phần trăm đều bằng 20%, nên MAPE bằng 20%. Bias bằng (20 − 40) / 2 = −10 lượt/giờ.

MAE cho biết độ lớn của sai lệch. Bias cho biết chiều lệch và có thể nhỏ do các sai số trái dấu bù nhau. Với MAPE, một giờ rất ít lượt thực tế có thể cho phần trăm sai số lớn dù số lượt dự báo sai khá nhỏ.

<a name="part2"></a>

## CHƯƠNG 2. THỰC HIỆN BÀI TẬP LỚN TRÊN DỮ LIỆU SEOUL BIKE

<a name="s21"></a>

### 2.1. Thu thập và làm sạch dữ liệu

<a name="raw"></a>

#### 2.1.1. Thu thập dữ liệu và đọc bảng gốc

Nhóm sử dụng Seoul Bike Sharing Demand từ UCI Machine Learning Repository, giấy phép CC BY 4.0 [1]. Tệp CSV gốc có 8.760 dòng và 14 cột. Mỗi dòng ghi nhận một giờ trong khoảng từ 0h ngày 01/12/2017 đến 23h ngày 30/11/2018. Notebook đọc bản CSV cục bộ nếu đã có. Khi thiếu tệp, mã tải gói ZIP từ UCI và trích CSV.

Các cột gồm ngày và giờ, số lượt thuê, tám thông số thời tiết (nhiệt độ, độ ẩm, tốc độ gió, tầm nhìn, điểm sương, bức xạ mặt trời, mưa và tuyết), mùa, ngày lễ và trạng thái hoạt động. Biến cần dự báo là Rented Bike Count.

<a name="bang-3"></a>

**Bảng 2.1. Bốn cột được hiển thị khi đọc dữ liệu gốc**

| Date | Hour | Rented Bike Count | Functioning Day |
| --- | --- | --- | --- |
| 01/12/2017 | 0 | 254 | Yes |
| 01/12/2017 | 1 | 204 | Yes |
| 01/12/2017 | 2 | 173 | Yes |

*Ô đầu tiên lấy ba dòng và bốn cột để xem nhanh. Tệp nguồn vẫn chứa đủ 14 cột.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=b4a244ad)

##### Cách đọc một dòng trước khi xử lý

Dòng đầu cho biết hệ thống ghi nhận 254 lượt trong giờ bắt đầu lúc 0h ngày 01/12/2017. Giá trị Yes cho biết hệ thống phục vụ trong giờ đó. Sang dòng thứ hai, ngày vẫn giữ nguyên, giờ chuyển sang 1h, số lượt giảm còn 204. Đây là hai lần quan sát riêng của toàn thành phố. Cột Hour chỉ có 24 giá trị trong khi chuỗi có hàng nghìn dòng, vì vậy muốn xác định duy nhất một quan sát phải ghép cả ngày lẫn giờ.

<a name="audit"></a>

#### 2.1.2. Chuẩn hóa và đối chiếu lịch giờ

<a name="bang-4"></a>

**Bảng 2.2. Ba phép chuyển đổi trên dòng đầu tiên**

| Trường ban đầu | Sau chuẩn hóa | Cách diễn giải |
| --- | --- | --- |
| 01/12/2017 và 0 | 2017-12-01 00:00:00 | Ngày/tháng/năm ghép với giờ. |
| Holiday = No Holiday | is_holiday = 0 | Đây là ngày ngoài lễ. |
| Functioning Day = Yes | is_functioning = 1 | Hệ thống phục vụ trong giờ. |

Mã kiểm tra tập tên cột trước khi đổi tên và đọc ngày theo đúng định dạng ngày/tháng/năm. Bước này tránh việc hiểu 01/12 là ngày 12 tháng 1. Các trường đo lường được ép kiểu số. Sau đó, nhóm sắp xếp timestamp tăng dần để thuận tiện đối chiếu từng mốc.

Nhóm lập lịch chuẩn theo bước một giờ từ đầu đến cuối kỳ. Mốc có trong lịch chuẩn mà thiếu trong bảng là giờ bị bỏ sót. Ngược lại, mốc xuất hiện ngoài lịch cần kiểm tra lại ngày hoặc giờ. Kết quả dưới đây được kiểm tra trước khi xuất tệp sạch.

<a name="bang-5"></a>

**Bảng 2.3. Bảy phép kiểm tra dữ liệu**

| Nội dung kiểm tra | Số phát hiện |
| --- | --- |
| Ô trống sau chuẩn hóa | 0 |
| Dòng gốc trùng hoàn toàn | 0 |
| Mốc giờ trùng | 0 |
| Giờ thiếu trong kỳ | 0 |
| Giờ ngoài kỳ | 0 |
| Lượt thuê âm hoặc không nguyên | 0 |
| Giờ đóng cửa có lượt thuê | 0 |

*Theo kết quả kiểm tra sau chuẩn hóa ở mục 1.2 trong notebook.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=bfc99e49)

Riêng 17 giờ có độ ẩm bằng 0% được giữ lại với cờ humidity_zero_flag. Cờ cho phép tìm lại các quan sát này khi khảo sát thời tiết. Ví dụ, lúc 7h ngày 19/05/2018 có 436 lượt thuê và độ ẩm ghi bằng 0%. Nhóm giữ giao dịch, giữ số đo gốc và đặt cờ bằng 1. Độ ẩm không nằm trong bốn đầu vào của cây ở mục 2.3.

<a name="clean"></a>

#### 2.1.3. Giữ giờ đóng cửa và xuất bảng sạch

Trạng thái hoạt động được ghi theo từng giờ. Ngày 06/10/2018 minh họa điều này. Hệ thống đóng từ 0h đến hết giờ 6h rồi mở lại từ 7h. Nếu loại bỏ cả ngày do có đóng cửa, nhóm sẽ mất 17 giờ quan sát hợp lệ.

<a name="hinh-1"></a>

![Hình 2.1. Lượt thuê theo giờ ngày 06/10/2018. Nền cam thể hiện các giờ hệ thống đóng cửa.](docs/hinh-bao-cao/01-gio-dong-cua.png)

*Hình 2.1. Lượt thuê theo giờ ngày 06/10/2018. Nền cam thể hiện các giờ hệ thống đóng cửa.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=bc1efc17)

Trong cả năm có 295 giờ đóng và 8.465 giờ mở. Bảng kiểm xác nhận các giờ đóng không phát sinh lượt thuê. Số 0 khi đóng cửa cho biết hệ thống không ghi nhận giao dịch trong giờ ấy. Cả 8.760 mốc giờ được giữ để tính độ trễ trên một chuỗi liên tục. Khi xây dựng mô hình, nhóm mới lọc theo trạng thái mở cửa.

<a name="bang-6"></a>

**Bảng 2.4. Trích ba dòng trong bảng sạch ngày 01/12/2017**

| Giờ | Lượt thuê | Nhiệt độ (°C) | Độ ẩm (%) | Mở cửa |
| --- | --- | --- | --- | --- |
| 00:00 | 254 | −5,2 | 37 | 1 |
| 01:00 | 204 | −5,5 | 38 | 1 |
| 02:00 | 173 | −6,0 | 39 | 1 |

*Bảng trích một số cột để đọc trên giấy. Bảng đầy đủ trong Colab gồm cả các cột thời tiết.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=bang-sach-15-cot)

<a name="s22"></a>

### 2.2. Khảo sát, tạo đặc trưng và đo hiệu năng

<a name="eda"></a>

#### 2.2.1. Nhịp thuê xe theo thứ và giờ

Nhóm khảo sát 5.784 giờ mở cửa trước ngày 01/08/2018. Tại mỗi giờ trong ngày, nhóm lấy trung bình số lượt của những ngày cùng thứ. Chẳng hạn, lúc 8h có 197.380 lượt trên 171 ngày trong tuần, tương ứng 1.154,27 lượt/giờ. Cùng khung giờ ấy, 25.518 lượt trên 70 ngày cuối tuần cho trung bình 364,54 lượt/giờ. Cách giới hạn thời gian này giữ các tháng kiểm định và kiểm tra ở ngoài giai đoạn khảo sát.

<a name="hinh-2"></a>

![Hình 2.2. Lượt thuê trung bình theo thứ. Các ô dùng chung thang trục tung để so sánh độ cao của các đỉnh.](docs/hinh-bao-cao/02-cac-thu-trong-tuan.png)

*Hình 2.2. Lượt thuê trung bình theo thứ. Các ô dùng chung thang trục tung để so sánh độ cao của các đỉnh.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=NFWMwREZFQll)

<a name="hinh-3"></a>

![Hình 2.3. Ngày thường và cuối tuần trên cùng thang đo, đơn vị lượt thuê trung bình mỗi giờ.](docs/hinh-bao-cao/03-ngay-thuong-cuoi-tuan.png)

*Hình 2.3. Ngày thường và cuối tuần trên cùng thang đo, đơn vị lượt thuê trung bình mỗi giờ.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=NFWMwREZFQll)

Ngày thường có hai đỉnh, khoảng 1.154 lượt/giờ lúc 8h và 1.536 lúc 18h. Cuối tuần đạt đỉnh khoảng 1.013 lượt/giờ lúc 17h. Hai đường này chỉ chia theo thứ trong tuần, nên mỗi nhóm vẫn có thể chứa ngày lễ.

<a name="hol"></a>

#### 2.2.2. So sánh bốn loại ngày

Để xem ngày lễ khác ngày thông thường ra sao trong mẫu, nhóm kết hợp hai cờ cuối tuần và ngày lễ. Hình 2.4 thể hiện nhịp trong từng nhóm. Hình 2.5 đặt cả bốn đường lên cùng trục để so sánh số lượt.

<a name="hinh-4"></a>

![Hình 2.4. Lượt thuê trung bình theo giờ của bốn loại ngày. Cả bốn ô dùng chung thang trục tung.](docs/hinh-bao-cao/04-bon-loai-ngay.png)

*Hình 2.4. Lượt thuê trung bình theo giờ của bốn loại ngày. Cả bốn ô dùng chung thang trục tung.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=3FnM0fTXBQh-)

<a name="hinh-5"></a>

![Hình 2.5. Bốn loại ngày trên cùng thang đo. Tại 18h, ngày thường ngoài lễ có khoảng 1.584 lượt/giờ, ngày lễ cuối tuần khoảng 189.](docs/hinh-bao-cao/05-so-sanh-loai-ngay.png)

*Hình 2.5. Bốn loại ngày trên cùng thang đo. Tại 18h, ngày thường ngoài lễ có khoảng 1.584 lượt/giờ, ngày lễ cuối tuần khoảng 189.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=3FnM0fTXBQh-)

Các nhóm có số giờ quan sát khác nhau, gồm 3.888 giờ ngày thường ngoài lễ, 1.608 giờ cuối tuần ngoài lễ, 216 giờ lễ trong tuần và 72 giờ lễ cuối tuần. Với nhóm cuối cùng, mỗi giờ trong ngày chỉ có ba quan sát. Ở 18h, con số 1.536 trên Hình 2.3 gộp cả những ngày lễ rơi vào giữa tuần. Con số 1.584 trên Hình 2.5 chỉ xét ngày thường ngoài lễ. Hai giá trị khác nhau vì mẫu dùng để tính trung bình đã thay đổi.

<a name="feat"></a>

#### 2.2.3. Tạo đầu vào cho giờ cần dự báo

Người 2 tính lag_1 và lag_24 trên toàn bộ chuỗi trước khi lọc giờ đóng cửa. Cây dùng bốn cột gồm hour (giờ), weekend (cờ cuối tuần), is_holiday (cờ ngày lễ) và lag_1. Riêng lag_24 phục vụ mốc so sánh. Từ 8.465 giờ mở còn 8.464 dòng đủ bốn đầu vào, do giờ đầu chưa có lượt thuê của giờ trước.

<a name="bang-7"></a>

**Bảng 2.5. Ba dòng đầu đủ điều kiện ngày 01/12/2017**

| Giờ | hour | weekend | is_holiday | lag_1 | Lượt thực tế |
| --- | --- | --- | --- | --- | --- |
| 01:00 | 1 | 0 | 0 | 254 | 204 |
| 02:00 | 2 | 0 | 0 | 204 | 173 |
| 03:00 | 3 | 0 | 0 | 173 | 107 |

*Ví dụ, khi dự báo 01:00, lag_1 bằng 254. Thực tế của giờ 01:00 về sau ghi nhận 204 lượt.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=f796088d)

##### Trường hợp hệ thống vừa mở cửa trở lại

Đây là lúc thứ tự các thao tác quyết định giá trị đầu vào. Xem các mốc liên tiếp trong bảng sạch ngày 06/10/2018. Hệ thống mở lại vào 7h sau nhiều giờ đóng. Tính shift(1) trên toàn chuỗi giúp 7h nhận đúng số lượt của 6h.

<a name="bang-8"></a>

**Bảng 2.6. Tạo lag_1 tại ranh giới đóng và mở cửa**

| Ngày và giờ | Có phục vụ | Lượt thực tế | lag_1 | Giữ để dự báo? |
| --- | --- | --- | --- | --- |
| 06/10, 06:00 | 0 | 0 | 0 | Không |
| 06/10, 07:00 | 1 | 5 | 0 | Có |
| 06/10, 08:00 | 1 | 6 | 5 | Có |

Nếu lọc giờ đóng cửa trước khi dịch dòng, quan sát ngay trước 7h sẽ là 23h ngày 05/10 với 4 lượt. Độ trễ tính sai khi đó là 4. Giá trị đúng là 0, vì 6h ngày 06/10 hệ thống vẫn đóng. Sang 8h, cây lại có thể dùng 5 lượt thực tế vừa ghi nhận lúc 7h.

*Bảng được đối chiếu từ CSV sạch và phép shift(1) ở mục 2.2 của Colab.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=f796088d)

Bước tạo đặc trưng giữ cả hai cột trễ trong bảng cho các mục đích khác nhau. Một dòng đủ điều kiện học cây khi hệ thống mở và bốn cột đầu vào của cây đã có giá trị. Danh sách đó không bao gồm lag_24, nên giờ thiếu độ trễ 24 giờ ở đầu chuỗi vẫn có thể dùng để học cây nếu đã có lag_1.

<a name="perf"></a>

#### 2.2.4. So sánh thời gian tính trung bình theo giờ

Hai công cụ cùng chia dữ liệu thành 24 nhóm theo giờ trong ngày rồi tính trung bình số lượt mỗi nhóm. Nhóm nhân bản dữ liệu để tạo 10 quy mô, nạp sẵn dữ liệu vào bộ nhớ đệm của Spark, chạy làm nóng một lần rồi lấy trung vị của năm lần đo. Spark chạy cục bộ với hai luồng.

Bảng 2.7 sử dụng số đo trong tệp [hieu_nang.csv](ket_qua/hieu_nang.csv) của nhóm. Hai công cụ cùng tính lượt thuê trung bình theo giờ. Mỗi giá trị là trung vị của năm lần đo sau một lần làm nóng. Thời gian có thể thay đổi khi chạy lại.

<a name="bang-9"></a>

**Bảng 2.7. Thời gian trung vị của lần chạy notebook trên CPU**

| Số dòng | Pandas (ms) | Spark (ms) | Spark / Pandas |
| --- | --- | --- | --- |
| 8.760 | 0,44 | 209,78 | 481,95 |
| 438.000 | 8,42 | 187,20 | 22,24 |
| 876.000 | 10,89 | 180,92 | 16,62 |
| 2.190.000 | 28,11 | 190,47 | 6,78 |
| 4.380.000 | 64,15 | 218,36 | 3,40 |
| 8.760.000 | 115,21 | 341,51 | 2,96 |
| 21.900.000 | 260,91 | 730,50 | 2,80 |
| 43.800.000 | 577,09 | 1.548,67 | 2,68 |
| 65.700.000 | 1.051,80 | 2.120,21 | 2,02 |
| 87.600.000 | 1.245,29 | 3.129,01 | 2,51 |

*Thời gian chỉ tính bước tổng hợp. Spark 4.0.5, Pandas 2.2.3. Tỉ số được tính trước khi làm tròn.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=01f49f43)

##### Đọc kết quả tại hai đầu của thí nghiệm

Ở mức 8.760 dòng, Pandas cần 0,44 ms, Spark cần 209,78 ms. Ở mức lớn nhất, nhóm lặp 8.760 dòng gốc 10.000 lần. Phép tính vẫn trả về 24 nhóm giờ ở cả hai quy mô.

Tỉ số ở cột cuối bằng thời gian Spark chia cho thời gian Pandas. Tại 87,6 triệu dòng, Spark mất 2,51 lần thời gian của Pandas. Các số đo chỉ tính bước tổng hợp sau khi đã nạp dữ liệu.

Pandas nhanh hơn ở cả 10 quy mô của lần chạy này. Tại 87,6 triệu dòng, Pandas mất 1,25 giây và Spark mất 3,13 giây. Dữ liệu nhân bản chỉ dùng để thử tải. Kết quả phụ thuộc vào cấu hình máy.

<a name="s23"></a>

### 2.3. Xây dựng hai cách dự báo

<a name="pipeline"></a>

#### 2.3.1. Thiết lập mốc và cây hồi quy

Người 3 dùng cùng một bảng giờ hợp lệ cho hai cách dự báo. Mốc lấy trực tiếp giá trị lag_24. Với cây, VectorAssembler ghép bốn cột đã chọn theo thứ tự cố định rồi chuyển vector cho DecisionTreeRegressor. Cây dùng maxDepth = 6, minInstancesPerNode = 20 và seed = 42. Nhóm giữ cấu hình này cho cả bốn kỳ đánh giá.

<a name="hinh-6"></a>

**Bốn đầu vào** (giờ, cờ cuối tuần, cờ ngày lễ, lượt thuê giờ trước) → **VectorAssembler** (ghép thành vector) → **Cây hồi quy** (dự báo số lượt).

*Sơ đồ 2.1. Các bước xử lý của cây, diễn giải từ mã Spark ML. Mốc cùng giờ hôm trước lấy lag_24 riêng.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=c5b15cc5)

##### Cùng dự báo lúc 0h ngày 01/08/2018

Mốc dùng 901 lượt đã ghi lúc 0h ngày 31/07, vì vậy trả về 901 ngay. Cây dùng một bộ thông tin khác. Lúc 23h ngày 31/07 vừa ghi nhận 1.097 lượt. Ngày kế tiếp là thứ Tư và ngoài lễ. Bốn giá trị được ghép theo đúng thứ tự của VectorAssembler như Bảng 2.8.

<a name="bang-10"></a>

**Bảng 2.8. Vector đầu vào của cây tại 0h ngày 01/08**

| Vị trí | Cột | Giá trị | Ý nghĩa tại giờ cần dự báo |
| --- | --- | --- | --- |
| 1 | hour | 0 | Giờ bắt đầu lúc nửa đêm. |
| 2 | weekend | 0 | Thứ Tư, ngày trong tuần. |
| 3 | is_holiday | 0 | Lịch ghi nhận ngày ngoài lễ. |
| 4 | lag_1 | 1.097 | Lượt thuê ở giờ 23h vừa kết thúc. |

Giờ cần đoán về sau ghi nhận 875 lượt. Con số này được giữ ở cột actual để đánh giá. Cả 901 của mốc và bốn giá trị của cây đều lấy được trước khi biết 875. Mục 2.3.2 theo đúng bộ bốn giá trị này qua cây đã học để giải thích kết quả.

<a name="bang-11"></a>

**Đối chiếu mô hình trên 744 giờ mở cửa tháng 8**

| Phương pháp | MAE (lượt/giờ) | RMSE (lượt/giờ) |
|---|---:|---:|
| Cùng giờ hôm trước | 260,75 | 424,63 |
| Cây sâu 4 | 193,54 | 294,82 |
| Cây sâu 6 (dùng trong bài) | 139,54 | 214,77 |
| Cây sâu 8 | 116,46 | 177,45 |
| Random Forest (20 cây, sâu 6) | 133,54 | 205,24 |

Tháng 8, cây sâu 8 có MAE thấp nhất (116,46 lượt/giờ). Nhóm dùng cây sâu 6 (139,54 lượt/giờ) để dễ theo dõi các nhánh và giải thích dự báo. Tháng 11 dành cho lần kiểm tra cuối. [Bảng kết quả](ket_qua/so_sanh_mo_hinh_p3.csv)

<a name="treepath"></a>

#### 2.3.2. Theo một dự báo qua các nhánh của cây

Để giải thích vì sao cây đưa ra một con số cụ thể, nhóm đối chiếu cây của kỳ tháng 8 bằng cùng dữ liệu, bốn đặc trưng và cấu hình trong notebook. Trước ngày 01/08 có 5.783 giờ huấn luyện. Với giờ ví dụ, giá trị lag_1 là 1.097 và hour là 0. Bảng dưới lần theo các điều kiện mà quan sát này thỏa mãn.

<a name="bang-12"></a>

**Bảng 2.9. Đường đi của quan sát 0h ngày 01/08 trong cây hồi quy**

| Lần chia | Cột xét | Giá trị đầu vào | Điều kiện thỏa | Số giờ học còn lại |
| --- | --- | --- | --- | --- |
| 1 | lag_1 | 1.097 | > 869,5 | 1.627 |
| 2 | lag_1 | 1.097 | ≤ 1.437,5 | 904 |
| 3 | lag_1 | 1.097 | ≤ 1.159,0 | 542 |
| 4 | hour | 0 | ≤ 2,5 | 79 |
| 5 | lag_1 | 1.097 | > 971,5 | 49 |
| 6 | lag_1 | 1.097 | > 1.060,5 | 24 |

*Bảng diễn giải được dựng từ cây chạy lại theo ô Spark ML để đối chiếu dự báo 810,6 của notebook.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=0cc2c5ef)

Ở lần chia đầu tiên, 1.097 lớn hơn 869,5 nên quan sát đi vào nhánh chứa 1.627 giờ học. Qua hai lần so tiếp theo, còn 542 giờ. Điều kiện hour ≤ 2,5 giữ lại những giờ bắt đầu lúc 0h, 1h hoặc 2h trong nhánh đó. Sau hai lần chia cuối, lá chứa 24 giờ học.

Số lượt thực tế của 24 giờ ở lá cộng lại bằng 19.454. Dự báo tại lá bằng 19.454 / 24 = 810,58 lượt, làm tròn thành 810,6. Cây đã gom những giờ có điều kiện tương tự rồi lấy trung bình. Vì vậy kết quả có phần thập phân dù mỗi quan sát gốc là một số nguyên.

Trên đường đi của riêng quan sát này, cây chỉ xét lag_1 và hour. Bốn cột vẫn được cung cấp cho mô hình. Một đường đi cụ thể chỉ dùng các phép chia xuất hiện trên các nhánh mà quan sát đi qua.

<a name="handoff"></a>

#### 2.3.3. Huấn luyện và dự báo tháng 8

Hàm forecast(start, end) huấn luyện bằng những dòng có timestamp trước start. Dữ liệu chấm kéo dài từ start đến ngay trước end. Cây giữ nguyên trong suốt kỳ đó. Sau mỗi giờ, số lượt thực tế vừa ghi nhận trở thành lag_1 cho giờ tiếp theo.

<a name="bang-13"></a>

**Bảng 2.10. Năm dự báo đầu tiên của kỳ tháng 8, ngày 01/08/2018**

| Giờ | Thực tế | Hôm trước | Cây hồi quy |
| --- | --- | --- | --- |
| 00:00 | 875 | 901 | 810,6 |
| 01:00 | 724 | 695 | 691,9 |
| 02:00 | 501 | 476 | 506,1 |
| 03:00 | 362 | 334 | 365,3 |
| 04:00 | 250 | 244 | 228,5 |

*Trích năm dòng đầu của bảng august. Dự báo cây được làm tròn đến một chữ số thập phân.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=0cc2c5ef)

Ở 0h, thực tế là 875 lượt. Mốc dự báo 901 nên thừa 26 lượt. Cây dự báo khoảng 810,6 nên thiếu khoảng 64,4 lượt. Ở riêng giờ này mốc gần thực tế hơn. Ở 1h, số 875 vừa quan sát lúc 0h trở thành lag_1. Mốc lấy 695 lượt từ 1h hôm trước, còn cây dùng đầu vào mới để trả 691,9 lượt. Nhóm cập nhật thông tin đầu vào mỗi giờ, còn mô hình học từ 5.783 giờ vẫn giữ cố định suốt tháng 8.

<a name="hinh-7"></a>

**Mức độ quan trọng của bốn đầu vào trong cây học trước tháng 8**

![Mức độ quan trọng của bốn đầu vào trong cây học trước tháng 8](ket_qua/do_quan_trong_dac_trung.png)

*Độ quan trọng của từng đầu vào trong cây học trước tháng 8. Thanh dài hơn cho biết cột giúp cây giảm sai số nhiều hơn khi chia nhánh.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=0cc2c5ef)

<a name="s24"></a>

### 2.4. Kiểm định và đánh giá kết quả

<a name="split"></a>

#### 2.4.1. Chia tập theo tháng

Nhóm kiểm định lần lượt trên tháng 8, 9 và 10/2018. Trước mỗi kỳ, cây được học lại bằng toàn bộ các giờ đủ điều kiện trước tháng đó. Cuối cùng, nhóm dùng dữ liệu đến hết tháng 10 để huấn luyện và chấm riêng trên tháng 11.

<a name="bang-14"></a>

**Bảng 2.11. Bốn kỳ đánh giá theo thứ tự thời gian**

| Kỳ chấm | Tập học đến hết | Số giờ học | Số giờ chấm |
| --- | --- | --- | --- |
| Tháng 8 | 31/07/2018 | 5.783 | 744 |
| Tháng 9 | 31/08/2018 | 6.527 | 624 |
| Tháng 10 | 30/09/2018 | 7.151 | 665 |
| Tháng 11 | 31/10/2018 | 7.816 | 648 |

##### Cách đối chiếu số giờ của một kỳ

Tháng 8 có 31 × 24 = 744 giờ lịch và đủ 744 giờ mở. Khi chuyển sang tháng 9, tập học tăng từ 5.783 lên 6.527 giờ, đúng bằng 744 giờ vừa qua. Tháng 9 có 720 giờ lịch nhưng chỉ 624 giờ đủ điều kiện chấm. Vì thế, đến đầu tháng 10, tập học tăng thêm 624 và đạt 7.151 giờ.

Tương tự, tháng 10 đóng góp 665 giờ cho lần học cuối. Tập học tháng 11 có 7.151 + 665 = 7.816 giờ. Tháng 11 có 720 giờ lịch, trong đó 72 giờ đóng cửa, nên còn 648 giờ chấm. Tập học gồm 7.816 giờ và tập kiểm tra gồm 648 giờ, tổng cộng 8.464 giờ đủ điều kiện dự báo.

##### Mô phỏng tình huống sử dụng

Vào đầu tháng 11, mô hình đã học đến hết 31/10. Khi dự báo cho 1h ngày 01/11, số thực tế của 0h ngày đó đã được ghi nhận và có thể dùng làm lag_1. Đây là dự báo trước một giờ được lặp lại trong tháng. Nếu muốn đứng từ đầu tháng và đoán liên tục cho cả tháng, sẽ phải thiết kế lại cách lấy lịch sử.

*Đối chiếu các mốc bắt đầu và kết thúc của bốn kỳ trong danh sách periods.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=34d60ac7)

<a name="metrics"></a>

#### 2.4.2. So sánh sai số qua bốn kỳ

<a name="bang-15"></a>

**Bảng 2.12. MAE và RMSE tính bằng lượt/giờ, MAPE tính bằng %**

| Tháng | Phương pháp | MAE | RMSE | MAPE (%) |
| --- | --- | --- | --- | --- |
| T08 | Hôm trước | 260,75 | 424,63 | 94,02 |
| T08 | Cây hồi quy | 139,54 | 214,77 | 24,86 |
| T09 | Hôm trước | 361,11 | 594,68 | 77,39 |
| T09 | Cây hồi quy | 131,30 | 197,65 | 19,88 |
| T10 | Hôm trước | 347,42 | 592,90 | 80,59 |
| T10 | Cây hồi quy | 141,41 | 206,69 | 33,95 |
| T11 | Hôm trước | 238,62 | 408,99 | 145,01 |
| T11 | Cây hồi quy | 122,06 | 177,39 | 24,58 |

*Trích bảng điểm trong Colab. Hai cách được chấm trên cùng các giờ mở cửa của từng tháng.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=luu-bang-danh-gia)

Cây có sai số thấp hơn mốc ở cả ba chỉ số trong bốn kỳ. Riêng tháng 11, MAE giảm từ 238,62 xuống 122,06 lượt/giờ. Chênh lệch là 116,56 lượt/giờ, tương ứng mức giảm khoảng 48,8%. RMSE của cây cũng thấp hơn, cho thấy các sai lệch lớn có ảnh hưởng nhỏ hơn đến kết quả tổng hợp.

MAPE tháng 11 của mốc đạt 145,01%. Mức này có thể xảy ra khi sai số của một số giờ lớn so với số lượt thực tế ở những giờ đó. Vì đơn vị vận hành là lượt thuê, nhóm dùng MAE làm chỉ số chính để diễn giải. MAPE 24,58% của cây là trung bình các tỉ lệ theo giờ. Nó khác với phép lấy tổng sai số tuyệt đối chia cho tổng lượt của cả tháng.

##### Mức cải thiện có ổn định qua các kỳ?

Lấy MAE của mốc làm mẫu số, cây giảm MAE lần lượt 46,5% trong tháng 8, 63,6% trong tháng 9 và 59,3% trong tháng 10. Tháng 9 có mức giảm tương đối lớn nhất trong ba kỳ. Tháng 11 là lần kiểm tra cuối riêng biệt với mức giảm 48,8%. Các con số theo tháng giúp thấy lợi thế của cây thay đổi theo kỳ chấm.

<a name="week"></a>

#### 2.4.3. Diễn biến dự báo trong tuần cuối tháng 11

Để quan sát cách hai phương pháp bám theo nhu cầu trong ngày, nhóm chọn khoảng 24–30/11/2018. Tuần này có 168 giờ được chấm. Trong hình, đường thực tế và hai đường dự báo dùng chung đơn vị lượt thuê/giờ. Ở một thời điểm, khoảng cách theo chiều dọc càng lớn thì dự báo càng lệch thực tế.

<a name="hinh-8"></a>

![Hình 2.6. Lượt thuê thực tế và hai dự báo từ 24 đến 30/11/2018.](docs/hinh-bao-cao/06-du-bao-tuan-cuoi.png)

*Hình 2.6. Lượt thuê thực tế và hai dự báo từ 24 đến 30/11/2018.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=0fc5cd85)

<a name="bang-16"></a>

**Bảng 2.13. Ba giờ đầu của tuần minh họa, ngày 24/11/2018**

| Giờ | Thực tế | Hôm trước | Cây hồi quy |
| --- | --- | --- | --- |
| 00:00 | 499 | 470 | 402,96 |
| 01:00 | 507 | 401 | 402,96 |
| 02:00 | 335 | 279 | 402,96 |

Lúc 0h ngày 24/11, mốc dự báo 470 lượt, gần mức thực tế 499 hơn dự báo của cây là 402,96. Đến 2h, thực tế giảm xuống 335 còn cây vẫn dự báo 402,96. Một cây hồi quy có thể trả cùng một giá trị cho nhiều quan sát vì dự báo phụ thuộc vào giá trị trung bình tại lá.

Tuần minh họa giúp xác định những thời điểm hai đường đi lệch nhau. Kết luận định lượng của tháng dựa trên toàn bộ 648 giờ mở cửa ở Bảng 2.12. Nhờ vậy, một vài đỉnh dễ nhìn thấy trên hình sẽ không chi phối cách đánh giá cả tháng.

<a name="errors"></a>

#### 2.4.4. Những giờ còn khó dự báo

Người 4 gom sai số của cây trong tháng 11 theo 24 khung giờ. MAE được tính từ độ lệch tuyệt đối của từng quan sát trong nhóm giờ đó. Để biết cây thường nghiêng về phía nào, nhóm tính thêm bias theo quy ước dự báo trừ thực tế.

<a name="hinh-9"></a>

![Hình 2.7. MAE của cây hồi quy theo giờ trong ngày, tính trên các giờ mở cửa của tháng 11.](docs/hinh-bao-cao/07-sai-so-theo-gio.png)

*Hình 2.7. MAE của cây hồi quy theo giờ trong ngày, tính trên các giờ mở cửa của tháng 11.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=sai-so-theo-gio)

<a name="bang-17"></a>

**Bảng 2.14. Ba khung giờ có MAE cao nhất**

| Giờ | MAE (lượt/giờ) | Bias (lượt/giờ) | Hướng lệch trung bình |
| --- | --- | --- | --- |
| 19h | 327,9 | +325,9 | Dự báo thừa |
| 18h | 319,4 | −141,5 | Dự báo thiếu |
| 23h | 302,8 | +298,9 | Dự báo thừa |

19h đứng đầu với MAE 327,9 lượt/giờ và bias +325,9. Ở 18h, MAE cũng cao (319,4) nhưng bias âm (−141,5). Hai giờ liền nhau đều khó dự báo, song ở 18h cây thường ước lượng thấp còn ở 19h thường ước lượng cao. Vì vậy, chỉ nhìn vào MAE chung của tháng sẽ bỏ qua hướng lệch trái ngược này.

Thư mục ket_qua chứa bảng sai số (danh_gia.csv), dự báo tháng 11 (du_bao_thang_11.csv), thời gian xử lý (hieu_nang.csv), bảng so sánh tháng 8 (so_sanh_mo_hinh_p3.csv) và hình độ quan trọng của bốn đầu vào.

<a name="case"></a>

#### 2.4.5. Đối chiếu giờ có sai số cây lớn nhất

Ngoài kết quả trung bình theo khung giờ, có thể lần lại một tình huống cụ thể trong tệp dự báo. Khi sắp 648 giờ tháng 11 theo sai số tuyệt đối của cây, dòng đứng đầu là 18h ngày 04/11/2018. Bảng dưới trích thêm hai giờ liền kề để thấy sự thay đổi trong chiều hôm đó.

<a name="bang-18"></a>

**Bảng 2.15. Lượt thuê và dự báo chiều 04/11/2018**

| Giờ | Thực tế | Hôm trước | Cây hồi quy | Cây trừ thực tế |
| --- | --- | --- | --- | --- |
| 17:00 | 1.596 | 0 | 1.888,75 | +292,75 |
| 18:00 | 1.335 | 0 | 2.360,37 | +1.025,37 |
| 19:00 | 1.180 | 0 | 1.317,23 | +137,23 |

*Tính từ tệp du_bao_thang_11.csv do notebook xuất. Đây là phân tích bổ sung từ kết quả đã lưu.* · [Mở ô Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj#scrollTo=luu-bang-danh-gia)

##### Vì sao mốc hôm trước trả về 0?

Trong bảng sạch, lúc 18h ngày 03/11 hệ thống đóng cửa và ghi nhận 0 lượt. Vì mốc lấy số thuê đúng 24 giờ trước, nó dự báo 0 cho 18h ngày 04/11. Nhưng lúc 18h ngày 04/11 hệ thống mở và có 1.335 lượt. Sai số tuyệt đối của mốc là 1.335 lượt. Ví dụ này cho thấy một giới hạn cụ thể khi trạng thái hoạt động thay đổi giữa hai ngày.

##### Vì sao cần xem cả sai số từng giờ và sai số trung bình?

Lúc 17h ngày 04/11 có 1.596 lượt. Một giờ sau thực tế giảm xuống 1.335 trong khi cây dự báo 2.360,37. Như vậy cây dự báo thừa khoảng 1.025,37 lượt tại quan sát này. Trên cả tháng, bias của khung 18h lại là −141,5 lượt/giờ. Một quan sát có thể có hướng sai lệch khác với xu hướng trung bình của 27 quan sát cùng khung 18h.

Khi dùng kết quả để chuẩn bị xe, nhóm có thể đọc MAE để ước lượng độ lệch thường gặp, xem bias để biết hướng lệch, sau đó mở từng dòng dự báo ở giờ có rủi ro cao. Kết luận trên dựa vào số lượt và trạng thái phục vụ đã ghi nhận. Dữ liệu hiện có chưa xác định được nguyên nhân thực tế làm lượt thuê giảm trong chiều 04/11.

<a name="end"></a>

## KẾT LUẬN

Trên bộ dữ liệu Seoul Bike, nhóm xây dựng được quy trình từ kiểm tra chuỗi 8.760 giờ đến dự báo tổng lượt thuê của giờ mở cửa kế tiếp. Khảo sát cho thấy nhu cầu ngày thường tăng rõ ở 8h và 18h, trong khi đỉnh cuối tuần xuất hiện khoảng 17h. Khác biệt này giải thích vì sao giờ trong ngày và loại ngày được đưa vào mô hình.

Cây hồi quy dùng bốn đầu vào đã biết khi dự báo. Trên 648 giờ kiểm tra cuối cùng của tháng 11, cây đạt MAE 122,06 lượt/giờ so với 238,62 của mốc hôm trước, giảm 48,8%. Phép đo riêng về xử lý dữ liệu cho thấy Pandas nhanh hơn Spark cục bộ ở cả mười quy mô của phép tính trung bình theo giờ. Hai thí nghiệm lần lượt đánh giá độ chính xác của dự báo và thời gian thực hiện phép tổng hợp.

Kết quả có thể hỗ trợ chuẩn bị xe ở cấp toàn thành phố. Cần lưu ý độ lệch lớn vào 18–19h và giới hạn của một năm quan sát. Để quyết định nên đưa bao nhiêu xe tới một trạm cụ thể, cần bổ sung dữ liệu về lượt thuê và số xe sẵn có tại trạm đó.

<a name="refs"></a>

## TÀI LIỆU THAM KHẢO

[\[1\] Easwaramoorthy, S. (2020). Seoul Bike Sharing Demand. UCI Machine Learning Repository. DOI 10.24432/C5F62R. Giấy phép CC BY 4.0.](https://doi.org/10.24432/C5F62R)

[\[2\] Hyndman, R. J. và Athanasopoulos, G. (2021). Forecasting: Principles and Practice, ấn bản 3, chương 5. OTexts.](https://otexts.com/fpp3/toolbox.html)

[\[3\] Apache Spark. Classification and regression, mục Decision tree regression. Tài liệu thư viện MLlib.](https://spark.apache.org/docs/4.0.5/ml-classification-regression.html#decision-tree-regression)

[\[4\] Apache Spark. ML Pipelines. Tài liệu Spark 4.0.5.](https://spark.apache.org/docs/4.0.5/ml-pipeline.html)

[\[5\] Nhóm thực hiện đề tài 4. Seoul_Bike.ipynb. Mã nguồn, bảng kết quả và biểu đồ lưu trong Google Colab.](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj)

[\[6\] Nhóm thực hiện đề tài 4. Kho dự án seoul_bike trên GitHub.](https://github.com/dovantohhieu/seoul_bike)
