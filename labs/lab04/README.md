# Lab 04 — CNN cho phân loại ảnh và object detection

Lab này có hai phần. Phần A xây CNN bằng PyTorch để phân loại ảnh trên CIFAR-10 và so sánh với MLP. Phần B tìm hiểu lý thuyết object detection và thực hành với mô hình YOLO.

## Mục lục

* [Thông tin chung](#thông-tin-chung)
* [Mục tiêu học tập](#mục-tiêu-học-tập)
* [Kiến thức nền cần nắm](#kiến-thức-nền-cần-nắm)
* [Nội dung đề bài](#nội-dung-đề-bài)
* [Dữ liệu](#dữ-liệu)
* [Các bước thực hiện](#các-bước-thực-hiện)
* [Sản phẩm cần nộp](#sản-phẩm-cần-nộp)
* [Tiêu chí nghiệm thu](#tiêu-chí-nghiệm-thu)
* [Câu hỏi thảo luận](#câu-hỏi-thảo-luận)
* [Tài liệu tham khảo](#tài-liệu-tham-khảo)
* [Cấu trúc thư mục](#cấu-trúc-thư-mục)

## Thông tin chung

| Nội dung | Mô tả |
| --- | --- |
| Lab | Lab 04 |
| Chương | Chương 5 — CNNs (Part 1 và Part 2) |
| Practice | Practice 5 |
| Bài toán | Phân loại ảnh (phần A); phát hiện đối tượng (phần B) |
| Dữ liệu | CIFAR-10 (phần A); bộ object detection do lớp quy định, bộ mẫu COCO128 (phần B) |
| Công cụ | Python, PyTorch, torchvision; thư viện YOLO cho phần B |
| Notebook | `cnn_object_detection.ipynb` (trống, chưa có mã nguồn) |
| Nguồn đề | `Tài liệu DL/Chapter 5 - CNNs_Part1.pdf`, trang Practice 5; `Chapter 5 - CNNs (part2) - Object_Detection_Survey.pptx.pdf` |
| Đề bài đầy đủ | [description_lab_04.md](description_lab_04.md) |
| Presentation | [presentation_lab_04.md](presentation_lab_04.md) |

Trang Practice 5 trong slide chỉ ghi ba dòng: CNN cho phân loại ảnh với PyTorch, object detection from scratch, và object detection với YOLO. Phần yêu cầu chi tiết đã được diễn giải từ các slide liền trước; xem ghi chú nguồn trong description.

## Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Giải thích vai trò của lớp tích chập, hàm kích hoạt, pooling, lớp fully connected trong CNN.
2. Xây dựng CNN bằng PyTorch và huấn luyện trên dữ liệu ảnh.
3. So sánh CNN với MLP về số tham số và độ chính xác.
4. Trình bày pipeline object detection: mã hóa ground truth, hàm mất mát, giải mã dự đoán.
5. Phân biệt one-stage và two-stage detector.
6. Thực hành với một mô hình YOLO trên bộ dữ liệu object detection.

## Kiến thức nền cần nắm

* Phép tích chập, kernel, stride, padding, số kênh.
* Pooling và tác dụng giảm kích thước đặc trưng.
* Parameter sharing và translation invariance.
* Các kiến trúc CNN nổi tiếng: LeNet, AlexNet, VGG, GoogLeNet, ResNet, DenseNet, MobileNet, EfficientNet.
* Bốn thành phần của hệ thống object detection: mô hình, mã hóa ground truth, hàm mất mát, giải mã dự đoán.
* Anchor, label assignment, backbone.

## Nội dung đề bài

**Phần A — Phân loại ảnh với CNN**

* Xây dựng CNN bằng PyTorch: `nn.Conv2d`, hàm kích hoạt, `nn.MaxPool2d`, `Flatten`, `nn.Linear`.
* Huấn luyện và đánh giá trên CIFAR-10.
* So sánh với MLP (chỉ dùng lớp fully connected) về số tham số, thời gian huấn luyện, độ chính xác.
* Trực quan hóa loss, accuracy, ảnh dự đoán.

**Phần B — Object detection**

* Trình bày lý thuyết: one-stage và two-stage detector, backbone, anchor, label assignment, hàm mất mát.
* Huấn luyện hoặc dùng mô hình YOLO trên một bộ dữ liệu object detection.
* Đánh giá bằng chỉ số phát hiện đối tượng: mAP@0.5, mAP@0.5:0.95, precision, recall.
* Hiển thị ảnh có bounding box dự đoán và nhận xét các trường hợp sai.

Yêu cầu chi tiết (tham số kiến trúc, bảng so sánh, tham số huấn luyện YOLO) nằm trong [description_lab_04.md](description_lab_04.md).

## Dữ liệu

**Phần A**

* Bộ dữ liệu: CIFAR-10, 60.000 ảnh màu 32x32, 10 lớp (50.000 train, 10.000 test).
* Thư mục local: `data/cifar-10-batches-py/` trong `lab02/data/`, dùng lại được cho lab này.
* Nguồn: `https://data.brainchip.com/dataset-mirror/cifar10/cifar-10-python.tar.gz`.

**Phần B**

* Bộ mẫu: COCO128, 128 ảnh, 80 lớp COCO. Chỉ dùng để thử quy trình; thay bằng bộ dữ liệu lớp quy định khi làm bài chính thức.
* Thư mục local: `data/coco128/` gồm `images/` và `labels/`.
* Tải từ Google Drive: [lab04-coco128](https://drive.google.com/drive/folders/1kgCSp3dHT9P8W5Focj-ST3IYCGmgcZs2).
* Nguồn gốc: `https://github.com/ultralytics/assets/releases/download/v0.0.0/coco128.zip`.
* Cách dùng: giải nén `coco128.zip` vào `data/`.

## Các bước thực hiện

**Phần A**

1. Nạp CIFAR-10, chia train / validation / test, ghi rõ transforms và giá trị chuẩn hóa.
2. Xây CNN bằng `nn.Module`. Ghi rõ số lớp tích chập, số filter, kernel size, padding, stride, số lớp pooling, số neuron lớp fully connected.
3. Ghi tổng số tham số. Thêm BatchNorm hoặc Dropout nếu dùng.
4. Chọn hàm mất mát, optimizer, learning rate, batch size, số epoch.
5. Huấn luyện, theo dõi loss và accuracy, lưu checkpoint tốt nhất theo validation.
6. Đánh giá trên test.
7. Huấn luyện MLP trên cùng dữ liệu, lập bảng so sánh với CNN.
8. Vẽ đồ thị loss và accuracy, hiển thị ảnh test kèm nhãn thật và nhãn dự đoán.

**Phần B**

1. Viết phần lý thuyết ngắn gọn cho báo cáo.
2. Chọn bộ dữ liệu object detection, ghi rõ tên, nguồn, số ảnh, số lớp.
3. Chọn mô hình YOLO và phiên bản thư viện, ghi rõ tham số huấn luyện chính.
4. Huấn luyện hoặc đánh giá mô hình pretrained trên bộ dữ liệu.
5. Báo cáo các chỉ số phát hiện, hiển thị ảnh có bounding box.
6. Nhận xét các trường hợp phát hiện sai.

## Sản phẩm cần nộp

| Sản phẩm | Nơi đặt |
| --- | --- |
| Notebook hoặc mã nguồn cho phần A và phần B | `cnn_object_detection.ipynb` |
| Báo cáo: kiến trúc CNN, bảng so sánh với MLP, lý thuyết object detection, kết quả YOLO | `report/index.html`, `report/assets/` |
| Đồ thị loss/accuracy, ảnh dự đoán, ảnh bounding box | `output/` |
| Checkpoint hoặc trọng số mô hình | `output/` |

## Tiêu chí nghiệm thu

* Phần A: CNN chạy được từ đầu đến cuối, có kết quả trên test và bảng so sánh với MLP.
* Phần A: báo cáo ghi rõ kiến trúc, số tham số, siêu tham số.
* Phần B: có phần tóm tắt lý thuyết object detection dựa trên Chương 5 Part 2.
* Phần B: có kết quả huấn luyện hoặc đánh giá YOLO kèm chỉ số và ảnh minh họa.
* Không dùng tập test trong quá trình chọn mô hình.

## Câu hỏi thảo luận

1. Vì sao CNN phù hợp với ảnh hơn MLP?
2. Parameter sharing và translation invariance của CNN đạt được nhờ đâu?
3. Pooling làm giảm gì và đánh đổi điều gì?
4. One-stage và two-stage detector khác nhau ở điểm nào?
5. Anchor là gì và ảnh hưởng thế nào đến kết quả phát hiện đối tượng?
6. Vì sao bài toán nhỏ thường bắt đầu từ mô hình pretrained?

## Tài liệu tham khảo

* Object Detection From Scratch in PyTorch: https://github.com/christopherbate/ObjectDetectionFromScratch
* PyTorch CIFAR-10 tutorial: https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html
* ResNet: https://pytorch.org/hub/pytorch_vision_resnet/
* DenseNet: https://github.com/pytorch/vision/blob/main/torchvision/models/densenet.py
* [Đề bài chi tiết](description_lab_04.md)
* [Presentation](presentation_lab_04.md)

## Cấu trúc thư mục

```text
lab04/
├── README.md
├── description_lab_04.md
├── presentation_lab_04.md
├── cnn_object_detection.ipynb
├── data/coco128/         # ảnh và nhãn YOLO (không đưa vào Git)
├── report/
│   ├── index.html
│   └── assets/
└── output/               # kết quả thực nghiệm (đưa vào Git)
```

## Trạng thái

Đề bài đã có. Notebook trống. Báo cáo là khung trang. Chưa có kết quả thực nghiệm.
