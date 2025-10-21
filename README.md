# Automatic_Number_Plate_Recognition-ANPR
Dự án này là một hệ thống Nhận dạng Biển số xe Tự động (LPR/ANPR) hoàn chỉnh, được xây dựng bằng cách kết hợp sức mạnh của mô hình phát hiện đối tượng YOLO và công nghệ Nhận dạng Ký tự Quang học (OCR).

Hệ thống được tối ưu hóa để xử lý hình ảnh và luồng video trong thời gian thực, tự động định vị và đọc biển số xe với độ chính xác vượt trội, phục vụ cho các ứng dụng đòi hỏi tốc độ và độ tin cậy cao như quản lý bãi đỗ xe thông minh, kiểm soát ra vào tự động, hệ thống giao thông thông minh (ITS).

Luồng xử lý (Pipeline) cốt lõi:
Thu nhận Hình ảnh (Input):
Nhận đầu vào là hình ảnh tĩnh (JPG, PNG) hoặc luồng video thời gian thực (từ webcam, camera IP, hoặc file video).

Giai đoạn 1: Phát hiện Biển số (Plate Detection) sử dụng YOLOv8:

Một mô hình YOLOv8 đã được huấn luyện tùy chỉnh (custom-trained) trên tập dữ liệu đa dạng về biển số xe.
Việc sử dụng kiến trúc YOLOv8 (với các cải tiến như GELAN và PGI) cho phép hệ thống đạt được độ chính xác (mAP) và tốc độ xử lý (FPS) vượt trội, giúp phát hiện biển số nhanh chóng ngay cả trong các điều kiện ánh sáng yếu, góc nhìn phức tạp hoặc khi xe đang di chuyển.

Giai đoạn 2: Trích xuất và Tiền xử lý (ROI Extraction & Pre-processing):
Từ tọa độ (bounding box) chính xác mà YOLOv8 cung cấp, hệ thống cắt (crop) Vùng quan tâm (Region of Interest - ROI) chứa biển số.
Ảnh biển số sau đó được tiền xử lý và hiệu chỉnh góc nghiêng (deskewing), chuyển đổi sang ảnh xám, nhị phân hóa (binarization) thích ứng để tối ưu hóa đầu vào cho mô hình OCR.
Giai đoạn 3: Nhận dạng Ký tự (Character Recognition) sử dụng OCR:

Ảnh biển số đã qua xử lý được đưa vào một công cụ OCR như Tesseract, EasyOCR, VietOCR, hoặc một mô hình CNN/Transformer tùy chỉnh đã được huấn luyện để nhận diện phông chữ và ký tự đặc thù của biển số xe.
Công cụ OCR phân tích hình ảnh và chuyển đổi các ký tự trên biển số thành một chuỗi văn bản (string) kỹ thuật số.
Xử lý Hậu kỳ & Đầu ra (Post-processing & Output):

Chuỗi văn bản từ OCR được chuẩn hóa loại bỏ các ký tự nhiễu, sắp xếp lại thứ tự nếu cần để đảm bảo tính toàn vẹn của dữ liệu.
Kết quả là chuỗi biển số hoàn chỉnh, sẵn sàng để ghi vào cơ sở dữ liệu, so sánh với danh sách quản lý (whitelist/blacklist), hoặc kích hoạt một hành động
