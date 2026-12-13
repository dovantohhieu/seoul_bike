# Dự báo nhu cầu thuê xe đạp công cộng

Đề tài số 4 của học phần **Phân tích dữ liệu lớn**, lớp **20261IT6077002**. Giảng viên hướng dẫn **ThS. Đỗ Mạnh Quang**. Khi một giờ vừa kết thúc, nhóm dùng số lượt thuê vừa ghi nhận và thông tin lịch để dự báo tổng lượt thuê của toàn Seoul trong giờ mở cửa kế tiếp.

**Bản dùng để nộp và thuyết trình** · [Colab chung của nhóm](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj) · [Đọc báo cáo trên GitHub](Bao_cao_Seoul_Bike.md) · [Tải báo cáo PDF (22 trang)](https://raw.githubusercontent.com/dovantohhieu/seoul_bike/main/Bao_cao_Seoul_Bike.pdf) · [PowerPoint (18 slide)](Slide_Seoul_Bike.pptx)

## Đọc báo cáo và tìm phần của từng người

PDF có **22 trang** tính cả bìa. Mục lục, danh mục hình ảnh và danh mục bảng biểu ở trang 2–4 của tệp (số in i–iii). Mở đầu ở trang 5 (số in 1), Chương 1 ở trang 6–8 (số in 2–4), Chương 2 ở trang 9–21 (số in 5–17). Kết luận và tài liệu tham khảo ở trang 22 (số in 18).

| Thành viên | Phần trong báo cáo | Mục Colab | Trang in | Trang trong tệp PDF | Slide |
|---|---|---|---:|---:|---:|
| 1. Đỗ Văn Tô Hiệu | [2.1. Thu thập và làm sạch dữ liệu](Bao_cao_Seoul_Bike.md#s21) | 1.1–1.3 | 5–7 | 9–11 | 3–4 |
| 2. Nguyễn Anh Tú | [2.2. Khảo sát, tạo đặc trưng và đo hiệu năng](Bao_cao_Seoul_Bike.md#s22) | 2.1–2.3 | 7–11 | 11–15 | 5–9 |
| 3. Nguyễn Lâm Kha | [2.3. Xây dựng mốc cùng giờ hôm trước và cây hồi quy](Bao_cao_Seoul_Bike.md#s23) | 3.1–3.2 | 11–13 | 15–17 | 10–13 |
| 4. Hồ Huy Tiến | [2.4. Kiểm định theo thời gian và đánh giá dự báo](Bao_cao_Seoul_Bike.md#s24) | 4.1–4.2 | 13–17 | 17–21 | 14–18 |

Các trang 11, 15 và 17 trong tệp PDF là trang chuyển tiếp giữa hai phần.

## Chạy trên Colab

1. Mở [Colab chung của nhóm](https://colab.research.google.com/drive/1Oen9rVpU_5zpIxodlHlfYXtl5-mUY0cj) và chọn môi trường **CPU**. Có thể xem ngay các bảng và biểu đồ đã lưu.
2. Để chạy lại, chọn **Thời gian chạy → Chạy tất cả**. Notebook tự tải CSV từ UCI khi chưa có dữ liệu gốc. Ô đo hiệu năng ở mục 2.3 tạo tối đa 87,6 triệu dòng thử tải và cần nhiều bộ nhớ nhất.
3. Mở mục **4.1** để xem bảng sai số theo tháng hoặc mục **4.2** để xem biểu đồ thực tế và dự báo trong tuần cuối tháng 11. Sau khi chạy, thư mục `ket_qua/` của phiên Colab chứa `danh_gia.csv` (điểm bốn kỳ), `du_bao_thang_11.csv` (648 dự báo theo giờ), `hieu_nang.csv` (thời gian xử lý) và [so_sanh_mo_hinh_p3.csv](ket_qua/so_sanh_mo_hinh_p3.csv) (so sánh mô hình tháng 8).

[Mở bản nộp bằng Colab](https://colab.research.google.com/github/dovantohhieu/seoul_bike/blob/main/Seoul_Bike.ipynb) để xem các bảng và biểu đồ đã lưu trong [notebook trên GitHub](Seoul_Bike.ipynb). Báo cáo và slide dùng số đo trong [hieu_nang.csv](ket_qua/hieu_nang.csv). Chạy lại ô 2.3 trên Colab chung có thể cho thời gian khác. [Thư mục kết quả](ket_qua/) có các CSV để đối chiếu và [biểu đồ bốn đầu vào của cây](ket_qua/do_quan_trong_dac_trung.png).

## Dữ liệu và mô hình

- **Dữ liệu** gồm 8.760 giờ từ 01/12/2017 đến 30/11/2018. Bảng gốc có 14 cột, bảng sạch có 15 cột. Nhóm giữ cả 295 giờ đóng cửa để tính đúng độ trễ theo đồng hồ. [CSV gốc](data/raw/SeoulBikeData.csv) · [CSV sạch](data/clean/seoul_bike_hourly.csv)
- **Đầu vào của cây** gồm giờ trong ngày (`hour`), cờ cuối tuần (`weekend`), cờ ngày lễ (`is_holiday`) và số lượt giờ trước (`lag_1`). Trong 8.465 giờ mở cửa, có 8.464 giờ đủ bốn đầu vào.
- **Hai cách dự báo** gồm mốc lấy số lượt cùng giờ hôm trước (`lag_24`) và cây hồi quy Spark ML. Cây có độ sâu tối đa 6, mỗi nút con có ít nhất 20 mẫu, seed 42. Bốn cột cây sử dụng được xác định bởi danh sách `features` ở mục 2.2 của Colab.

Tháng 8, cây sâu 8 có MAE thấp nhất (116,46 lượt/giờ). Nhóm dùng cây sâu 6 (139,54 lượt/giờ) để dễ theo dõi các nhánh và giải thích dự báo. Tháng 11 dành cho lần kiểm tra cuối.

## Kết quả chính

Nhóm lần lượt kiểm định trên tháng 8, 9 và 10/2018. Ở lần kiểm tra cuối, mô hình học từ **7.816 giờ trước tháng 11** rồi dự báo trên **648 giờ mở cửa tháng 11**. Cả hai phương pháp được chấm trên cùng các giờ.

| Phương pháp | MAE (lượt/giờ) | RMSE (lượt/giờ) | MAPE |
|---|---:|---:|---:|
| Cùng giờ hôm trước | 238,62 | 408,99 | 145,01% |
| Cây hồi quy | 122,06 | 177,39 | 24,58% |

Cây giảm **48,8% MAE** so với mốc hôm trước. Trong tháng 11, **19h** là khung giờ có MAE cao nhất của cây, khoảng 327,9 lượt/giờ.

Ở thí nghiệm hiệu năng, hai công cụ cùng tính lượt thuê trung bình theo 24 giờ trong ngày. Nhóm đo ở **10 quy mô**, chạy làm nóng một lần rồi lấy trung vị của **5 lần đo**. Tại mức 87,6 triệu dòng nhân bản, lần chạy notebook trên CPU ghi nhận **1,25 giây với Pandas** và **3,13 giây với Spark** trên một máy dùng hai luồng Spark. Thời gian thay đổi theo môi trường chạy.

## Nguồn

- Easwaramoorthy, S. (2020). *Seoul Bike Sharing Demand*. UCI Machine Learning Repository. [DOI](https://doi.org/10.24432/C5F62R) · [Giấy phép CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Apache Spark. [ML Pipelines](https://spark.apache.org/docs/4.0.5/ml-pipeline.html) · [Decision tree regression](https://spark.apache.org/docs/4.0.5/ml-classification-regression.html#decision-tree-regression)
