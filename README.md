# Seoul Bike · Dự báo lượt thuê trong giờ tiếp theo

Đề tài 4 của học phần Phân tích dữ liệu lớn. Mỗi khi một giờ kết thúc, nhóm dùng thông tin vừa ghi nhận để dự báo lượt thuê trong giờ kế tiếp **nếu hệ thống hoạt động**. Trên 648 giờ mở cửa của tháng 11/2018, cây hồi quy sai trung bình **123,1 lượt/giờ**, so với **238,6** của cách lấy cùng giờ hôm trước.

[Notebook đầy đủ](Seoul_Bike.ipynb) · [Mở trên Colab](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj) · [Báo cáo PDF](Bao_cao_Seoul_Bike.pdf) · [Slide thuyết trình](Slide_Seoul_Bike.pptx)

## Chạy bài

1. Mở notebook trên Colab và chọn **Thời gian chạy → Chạy tất cả**. Chọn CPU. Kết quả của lần chạy tham chiếu đã lưu sẵn để có thể xem ngay.
2. Nếu tài khoản Google của bạn chưa được cấp quyền mở bản Drive, tải **Seoul_Bike.ipynb** từ GitHub hoặc giải nén gói dự án. Mở [Colab](https://colab.research.google.com/), chọn **Tệp → Tải sổ tay lên** rồi chọn notebook. Không phải tải CSV riêng khi có Internet.
3. Mở **Mục lục** bên trái để chuyển đến đúng người. Phần 2 khởi động Spark. Cuối phần 4, các bảng kết quả nằm trong thư mục **ket_qua/**.

Chạy bằng Jupyter trên máy riêng: mở notebook từ thư mục dự án, dùng Python 3.10+ (bản thử dùng 3.12), Java 17 trở lên, pandas, NumPy, matplotlib và PySpark 4.0.1. Ô thiết lập tự cài PySpark nếu thiếu. Bản ZIP kèm sẵn CSV gốc để có thể đọc ngoại tuyến khi đã cài đủ thư viện.

## Bốn phần nằm ở đâu?

| Người | Nội dung, đầu ra | Mục notebook | Trang PDF | Slide |
|---|---|---|---|---|
| **1** | Tải UCI, kiểm tra đủ giờ, phân biệt đóng/mở, xuất CSV sạch. Giải thích ngày 06/10 bằng biểu đồ. | **1.1–1.3** | **1–5** | **1–4** |
| **2** | So sánh nhu cầu theo giờ và nhóm ngày, tạo 5 đầu vào, đo tốc độ Pandas–Spark. | **2.1–2.3** | **6–9** | **5–9** |
| **3** | Xây dựng mốc cùng giờ hôm trước và cây hồi quy Spark ML. Chạy ví dụ đầu tiên. | **3.1–3.2** | **10–11** | **10–13** |
| **4** | Kiểm định tháng 8–10, chấm tập cuối tháng 11, giải thích sai số và tuần minh họa. | **4.1–4.2** | **12–16** | **14–18** |

## Dữ liệu và cách dự báo

- Một năm từ **01/12/2017 đến 30/11/2018**, theo giờ Seoul. Có **8.760 mốc giờ duy nhất**, không thiếu giờ. Bảng gốc có 14 cột, bảng sạch có 15 cột.
- Giữ 295 giờ đóng cửa để chuỗi liên tục. Khi chấm dự báo, dùng giờ mở có đủ lịch sử. Còn **8.441 giờ** sau khi bỏ 24 giờ đầu chưa có số liệu cùng giờ hôm trước.
- Đầu vào ở giờ t gồm giờ trong ngày, cuối tuần, ngày lễ, lượt thuê giờ t−1 và giờ t−24. Ví dụ dự báo 18h dùng lượt lúc 17h vừa kết thúc. Mô hình không dùng thời tiết thực đo của giờ tương lai.
- Mốc so sánh lấy số lượt của cùng giờ hôm trước. Cây hồi quy dùng **Spark ML Pipeline**, độ sâu tối đa 6, ít nhất 20 mẫu ở mỗi nút con, seed 42. Cây cố định trong từng kỳ đánh giá, giá trị lịch sử được cập nhật sau mỗi giờ.
- Nhóm lần lượt học từ các tháng trước để kiểm định tháng 8, 9, 10; dùng toàn bộ các giờ hợp lệ đến hết tháng 10 để học và kiểm tra lần cuối trên tháng 11. Các hàng dữ liệu giữ nguyên thứ tự thời gian.

## Kết quả để đối chiếu

**Tập thử tháng 11/2018** · 7.793 giờ học, 648 giờ chấm. MAE và RMSE có đơn vị lượt/giờ. MAPE chỉ tính khi số thực dương.

| Phương pháp | MAE | RMSE | MAPE |
|---|---|---|---|
| Cùng giờ hôm trước | 238,6 | 409,0 | 145,0% |
| Cây hồi quy | 123,1 | 170,7 | 25,0% |

MAE giảm **48,4%** so với mốc. 19h có MAE lớn nhất của cây trong tháng thử. Dữ liệu là tổng lượt toàn thành phố nên chưa đủ để quyết định điều xe tới từng trạm.

**Phép đo hiệu năng** · Hai công cụ nhóm theo giờ và tính cùng 24 giá trị trung bình. Bản 876.000 dòng chỉ dùng đo tốc độ. Bảng là trung vị ba lần sau một lần làm nóng, không tính khởi động Spark, đọc CSV, tạo bản lặp và nạp bộ nhớ. Đã đối chiếu kết quả của hai công cụ.

| Số dòng | Pandas (ms) | Spark (ms) |
|---|---|---|
| 8.760 | 0,64 | 280,42 |
| 876.000 | 11,70 | 220,95 |

Lần đo tham chiếu dùng Pandas 2.2.3 và Spark 4.0.1 trên một máy, chế độ local[2]. Pandas nhanh hơn ở hai quy mô đã thử. Con số thời gian sẽ thay đổi theo môi trường.

## Các tệp bàn giao

| Tệp | Nội dung |
|---|---|
| [Seoul_Bike.ipynb](Seoul_Bike.ipynb) | Một notebook cho cả bốn người, có code, biểu đồ, kết quả và hướng dẫn đọc |
| [Báo cáo](Bao_cao_Seoul_Bike.pdf), [slide](Slide_Seoul_Bike.pptx) | 16 trang báo cáo theo 7 mục và 18 slide kèm ghi chú người nói |
| [Dữ liệu gốc](data/raw/SeoulBikeData.csv) | CSV UCI, mã chữ Latin-1 |
| [Dữ liệu sạch](data/clean/seoul_bike_hourly.csv) | Một dòng mỗi giờ, mã chữ UTF-8 |
| [Thời gian đo](ket_qua/hieu_nang.csv) | Thời gian Pandas và Spark tính bằng mili giây |
| [Điểm từng kỳ](ket_qua/danh_gia.csv) | Số giờ học/chấm và ba chỉ số của mỗi phương pháp |
| [Dự báo tháng 11](ket_qua/du_bao_thang_11.csv) | Từng giờ, số thực, mốc hôm trước, dự báo cây |

## Nguồn

- Easwaramoorthy, S. (2020). *Seoul Bike Sharing Demand*. UCI Machine Learning Repository. [Dữ liệu](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand) · [DOI](https://doi.org/10.24432/C5F62R) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Bảng sạch chuẩn hóa thời gian, tên cột, trạng thái, ngày lễ và thêm cờ độ ẩm.
- Apache Spark 4.0.1. [ML Pipelines](https://spark.apache.org/docs/4.0.1/ml-pipeline.html) · [Decision Tree Regression](https://spark.apache.org/docs/4.0.1/ml-classification-regression.html#decision-tree-regression).
