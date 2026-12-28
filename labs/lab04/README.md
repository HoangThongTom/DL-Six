# Lab 04 — CNN cho phân loại ảnh và object detection

| Nội dung | Mô tả |
| --- | --- |
| Chương | Chương 5 — CNNs (Part 1 và Part 2) |
| Practice | Practice 5 |
| Dữ liệu | CIFAR-10 (phần phân loại ảnh); bộ dữ liệu object detection do lớp quy định (phần phát hiện đối tượng) |
| Công cụ | Python, PyTorch, torchvision; thư viện YOLO (phần phát hiện đối tượng) |
| Trạng thái | Đề bài |

## Mục tiêu

Xây dựng CNN để phân loại ảnh bằng PyTorch. Nắm các thành phần của CNN: lớp tích chập, hàm kích hoạt, pooling, lớp fully connected. Tìm hiểu bài toán object detection và thực hành với YOLO.

## Nội dung đề bài

Phần A — Phân loại ảnh với CNN:

* Xây dựng CNN bằng PyTorch (`nn.Conv2d`, `nn.MaxPool2d`, lớp fully connected).
* Huấn luyện và đánh giá trên CIFAR-10.
* So sánh với MLP ở Lab 01 (chỉ dùng lớp fully connected).
* Trực quan hóa loss, accuracy, dự đoán trên ảnh test.

Phần B — Object detection:

* Trình bày các khái niệm chính: one-stage và two-stage detector, backbone, anchor, label assignment, hàm mất mát.
* Thực hành huấn luyện hoặc dùng mô hình YOLO trên một bộ dữ liệu object detection.
* Đánh giá bằng các chỉ số phát hiện đối tượng (ví dụ: mAP).

## Sản phẩm cần nộp

* Mã nguồn hoặc notebook cho phần A và phần B.
* Báo cáo: kiến trúc CNN, bảng so sánh với MLP, kết quả object detection, nhận xét.
* Biểu đồ và ảnh minh họa kết quả.

## Tài liệu

* [Đề bài chi tiết](description_lab_04.md)
* [Presentation](../../presentations/presentation_lab_04.md)
* Object Detection From Scratch in PyTorch: https://github.com/christopherbate/ObjectDetectionFromScratch

## File code

* `cnn_object_detection.ipynb`: notebook cua lab. Hien chi co ghi chu, chua co ma nguon.
