# Trực quan hóa Dữ liệu Khí hậu & Thủy văn Đa chiều

## Cấu trúc dự án

```
lab_03_multi_dimensional_data_visualization/
├── data/
│   ├── weather_data.csv          # Thời tiết hàng ngày nhiều thành phố (2016–2017)
│   ├── global_temp.csv           # Dị thường nhiệt độ toàn cầu NASA GISTEMP (1880–2025)
│   └── minnesota_weather.csv     # Tóm tắt thời tiết hàng tháng 6 địa điểm Minnesota (1927–1936)
├── src/
│   └── create_visualizations.py  # Script tạo biểu đồ
└── output/
    ├── weather_heatmap.png
    ├── weather_scatter.png
    ├── global_temp_heatmap.png
    └── minnesota_precip_line.png
```

## Tiền xử lý dữ liệu

**weather_data.csv** — Cột `precip` chứa giá trị chuỗi ký tự như `"T"` (trace precipitation). Chúng được ép kiểu sang số bằng `pd.to_numeric(..., errors="coerce")`, sau đó các giá trị `NaN` được điền bằng `0.0`. Cột `month` được trích xuất sẵn trong dữ liệu; dữ liệu được nhóm theo `city` và `month` để tính nhiệt độ trung bình.

**global_temp.csv** — File gốc của NASA GISTEMP có một dòng tiêu đề mô tả được bỏ qua bằng `skiprows=1`. Các ô thiếu được mã hóa bằng chuỗi `"***"` và được thay thế bằng `pd.NA` trước khi ép kiểu toàn bộ cột tháng sang `float`. Dữ liệu sau đó được chuyển từ dạng rộng (wide) sang dạng dài (long) bằng `melt()`, ánh xạ tháng sang số thứ tự, rồi xoay trở lại thành ma trận `Year × MonthNum` để vẽ heatmap.

**minnesota_weather.csv** — Dữ liệu sạch, không cần làm sạch đặc biệt. Cột `date` được tạo bằng cách kết hợp `year` và `mo` (tháng) với ngày cố định là 1 để tạo chuỗi thời gian liên tục cho biểu đồ đường.

## Cách chạy

```bash
pip install pandas matplotlib seaborn numpy
python src/create_visualizations.py
```

---

## Nhận xét khoa học

### 1. Bản đồ nhiệt nhiệt độ theo thành phố (`weather_heatmap.png`)

Heatmap cho thấy sự tương phản rõ rệt giữa các vùng khí hậu: **Bắc Kinh và Chicago** có biên độ nhiệt theo mùa lớn (dao động ~40–56 °F từ đông sang hè), phản ánh đặc trưng khí hậu lục địa. Ngược lại, **Auckland** duy trì nhiệt độ tương đối ổn định quanh năm (52–70 °F) do ảnh hưởng điều hòa của đại dương. **Mumbai** luôn ở mức trên 70 °F, xác nhận vị trí nhiệt đới của thành phố. **San Diego** dao động trong khoảng 59–73 °F, phản ánh khí hậu Địa Trung Hải điển hình với mùa hè ấm, mùa đông mát và biên độ nhiệt năm nhỏ.

### 2. Biểu đồ phân tán nhiệt độ vs. độ ẩm (`weather_scatter.png`)

Biểu đồ cho thấy **không có mối tương quan tuyến tính rõ ràng** giữa nhiệt độ và độ ẩm khi xét chung tất cả các thành phố — mỗi thành phố tạo thành một cụm đặc trưng riêng. **Mumbai** có cụm điểm phân bố ở góc trên phải (độ ẩm cao, nhiệt độ cao) với nhiều điểm kích thước lớn (mưa nhiều), cho thấy đặc trưng của mùa gió nhiệt đới. **Chicago và Bắc Kinh** có nhiều điểm ở vùng nhiệt độ thấp, độ ẩm biến thiên, khớp với mùa đông lạnh khô. **San Diego** tập trung thành cụm nhỏ ở vùng nhiệt độ trung bình (59–73 °F) với độ ẩm dao động vừa phải, phản ánh khí hậu ôn hòa, ít mưa đặc trưng của vùng ven biển phía tây nam nước Mỹ.

### 3. Bản đồ nhiệt dị thường nhiệt độ toàn cầu (`global_temp_heatmap.png`)

Xu hướng ấm lên toàn cầu hiện ra rõ ràng theo chiều dọc: **trước năm 1940** chủ yếu là sắc xanh (mát hơn mốc cơ sở 1951–1980), **từ thập niên 1980 trở đi** bị áp đảo bởi sắc đỏ (ấm hơn). Đặc biệt, **thập niên 2010–2020** có mật độ màu đỏ đậm cao nhất, cho thấy tốc độ ấm lên ngày càng tăng. Không có sự khác biệt rõ ràng theo mùa trong tín hiệu dài hạn — sự ấm lên diễn ra đồng đều trên cả 12 tháng.

### 4. Biểu đồ đường lượng mưa Minnesota (`minnesota_precip_line.png`)

Tất cả 6 địa điểm đều có **đỉnh lượng mưa vào các tháng hè** (tháng 6–8), phản ánh khí hậu lục địa ẩm của Minnesota. **Waseca và St. Paul** có xu hướng nhận được lượng mưa cao hơn so với **Morris và Crookston** — phù hợp với vị trí địa lý: các địa điểm phía nam và đông nhận ảnh hưởng ẩm ướt hơn từ vịnh Mexico. Sự gián đoạn nhỏ trên đường của Duluth vào cuối năm 1931 tương ứng với dữ liệu khuyết trong bộ gốc.