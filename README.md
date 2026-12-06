# Seoul Bike · Thu thập và làm sạch dữ liệu
Phần 1 của đề tài **Dự báo nhu cầu thuê xe đạp công cộng**. Mỗi dòng là số lượt thuê và điều kiện ghi nhận trong một giờ tại Seoul.

## Chạy trên Colab
Mở [Google Colab](https://colab.research.google.com/), chọn **File → Upload notebook** và tải lên `01_Thu_thap_va_lam_sach_Seoul_Bike.ipynb`. Chọn **Runtime → Run all**. Notebook tự tải tệp UCI khi chưa có bản gốc. Có thể xem ngay các kết quả đã lưu trong notebook. Để chạy ngoại tuyến trên Jupyter, giải nén cả gói và mở notebook từ thư mục này với Python, pandas và matplotlib.

| Tệp | Dùng để làm gì |
|---|---|
| `01_Thu_thap_va_lam_sach_Seoul_Bike.ipynb` | Xem các bước, bảng kiểm, biểu đồ giờ đóng cửa và xuất lại dữ liệu |
| `data/raw/SeoulBikeData.csv` | Đối chiếu với bản CSV nguyên gốc của UCI, mã chữ Latin-1 |
| `data/clean/seoul_bike_hourly.csv` | **Tệp bàn giao cho người 2**, mã chữ UTF-8 |

## Kết quả phần 1
- **8.760 giờ**, từ 00h ngày 01/12/2017 đến 23h ngày 30/11/2018. Bảng gốc có 14 cột, bảng sạch có 15 cột. Mỗi giờ xuất hiện đúng một lần. Số ô thiếu, số mốc giờ thiếu và số dòng trùng đều bằng 0.
- **8.465 giờ hoạt động và 295 giờ đóng cửa**. Cả 295 giá trị 0 lượt thuê đều thuộc giờ đóng cửa. Ngày 06/10/2018 chỉ đóng từ 00h đến 06h, sau đó có 17 giờ phục vụ. Giữ toàn bộ chuỗi và đánh dấu trạng thái từng giờ.
- **17 giờ ghi độ ẩm 0%**. Giữ nguyên số gốc và gắn cờ để có thể kiểm tra lại. Không điền giá trị thay thế hay xóa dòng.

## Người 2 đọc bảng nào?
Đọc CSV sạch theo đường dẫn dưới đây khi làm việc trong thư mục dự án. Nếu chỉ tải CSV sạch lên mục **Tệp** trong một Colab mới, dùng `/content/seoul_bike_hourly.csv`.

```python
import pandas as pd

bike = pd.read_csv("data/clean/seoul_bike_hourly.csv", parse_dates=["timestamp"])
bike_open = bike.loc[bike["is_functioning"].eq(1)].copy()
```

Dùng `bike_open` để phân tích nhu cầu trong giờ phục vụ. Khi tạo biến cùng giờ hôm trước, tính trên `bike` đầy đủ trước khi lọc. Dịch 24 dòng sau khi bỏ giờ đóng cửa có thể lấy nhầm giờ.

| Cột trong bảng sạch | Ý nghĩa |
|---|---|
| `timestamp`, `hour` | Ngày giờ địa phương tại Seoul và giờ trong ngày (0–23) |
| `rented_bike_count` | Số lượt thuê ghi nhận trong giờ, biến mục tiêu |
| `is_functioning`, `is_holiday` | 1 = đang phục vụ / ngày lễ tương ứng, 0 = đóng cửa / ngày thường tương ứng |
| `season` | Mùa theo nhãn gốc của UCI |
| `temperature_c`, `dew_point_c`, `humidity_pct` | Nhiệt độ (°C), điểm sương (°C), độ ẩm (%) |
| `wind_speed_m_s`, `visibility_10m` | Tốc độ gió (m/s), tầm nhìn tính theo đơn vị 10 m |
| `solar_radiation_mj_m2`, `rainfall_mm`, `snowfall_cm` | Bức xạ (MJ/m²), mưa (mm), tuyết (cm) |
| `humidity_zero_flag` | 1 khi nguồn ghi độ ẩm 0%, 0 ở các giờ còn lại |

## Nguồn
Easwaramoorthy, S. (2020). *Seoul Bike Sharing Demand*. UCI Machine Learning Repository. [Trang dữ liệu](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand) · [DOI](https://doi.org/10.24432/C5F62R) · [Giấy phép CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Bảng sạch chuẩn hóa tên cột, kiểu dữ liệu, mốc giờ, ngày lễ và trạng thái hoạt động, đồng thời thêm cờ độ ẩm.
