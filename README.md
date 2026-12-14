# Bản đồ và CSDL nhà máy điện Việt Nam

Đồ án học phần **Hệ thống thông tin không gian (GIS)**: một ứng dụng GIS đơn giản cho ngành điện, viết bằng Python.

## Chức năng
- Quản lý vị trí và thông tin 236 nhà máy điện Việt Nam (thủy điện, nhiệt điện, điện mặt trời, điện gió...)
- Chuyển hệ tọa độ từ WGS84 sang VN-2000 / UTM 48N để tính khoảng cách và diện tích theo mét
- Thiết kế CSDL gồm 3 bảng liên kết bằng khóa
- Phân tích không gian: nhà máy thuộc tỉnh nào, các tỉnh giáp ranh, hành lang 20 km quanh đường dây 500kV
- Thống kê công suất theo tỉnh và theo loại năng lượng
- Bản đồ web tương tác, xuất file GeoJSON/Shapefile mở được trong QGIS

## Cấu trúc thư mục
```
gis/
├── do_an_gis.ipynb        Notebook chính
├── requirements.txt       Danh sách thư viện
├── data/
│   ├── Provinces.geojson      Ranh giới 34 tỉnh/thành (sau sáp nhập 2025)
│   └── nha_may_dien_vn.csv    Danh sách nhà máy điện
└── output/                Kết quả (tạo ra khi chạy notebook)
    ├── hinh/                      Hình minh chứng (Hình 1 – Hình 7) dùng cho báo cáo
    ├── ban_do_nha_may_dien.html   Bản đồ web tương tác
    ├── nha_may_dien.geojson / .shp
    ├── tinh_cong_suat.geojson
    └── duong_day_500kv.geojson
```

## Cách chạy
1. Cài Python 3.10 trở lên
2. Cài thư viện:
   ```
   pip install -r requirements.txt
   ```
3. Mở `do_an_gis.ipynb` bằng VS Code hoặc Jupyter (`jupyter notebook`), chọn **Run All**
4. Mở `output/ban_do_nha_may_dien.html` bằng trình duyệt để xem bản đồ

## Mở trong QGIS
Layer → Add Layer → Add Vector Layer → chọn các file `.geojson` hoặc `.shp` trong thư mục `output/`.

## Công nghệ
Python, GeoPandas, Shapely, PyProj, Matplotlib, Folium, QGIS
