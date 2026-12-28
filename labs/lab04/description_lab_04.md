# Description — Lab 04: CNN cho phân loại ảnh và object detection

## 1. Thông tin chung

| Nội dung | Mô tả |
| --- | --- |
| Lab | Lab 04 |
| Chương | Chương 5 — CNNs (Part 1 và Part 2) |
| Practice | Practice 5 |
| Bài toán | Phân loại ảnh; phát hiện đối tượng (object detection) |
| Dữ liệu | CIFAR-10 (phần A); bộ dữ liệu object detection do lớp quy định (phần B) |
| Công cụ | Python, PyTorch, torchvision; thư viện YOLO cho phần B |
| Hình thức | Theo quy định của lớp (cá nhân hoặc nhóm) |

## 2. Đề bài gốc và ghi chú nguồn

Trong slide Chương 5 (Part 1), trang **Practice 5** chỉ ghi:

> **Practice 5 -**
>
> * CNNs for image classification with Pytorch
> * Object Detection From Scratch in PyTorch — https://github.com/christopherbate/ObjectDetectionFromScratch/blob/master/README.md
> * Object Detection YOLOs

Các slide trước trang Practice 5 trình bày: thành phần của CNN, cách CNN học, các kiến trúc CNN nổi tiếng (LeNet, AlexNet, VGG, GoogLeNet, ResNet, DenseNet, MobileNet, EfficientNet), và CNN cho phân loại ảnh với PyTorch.

Slide Chương 5 (Part 2) — **Object detection survey** trình bày: định nghĩa object detection, bốn thành phần của hệ thống (mô hình, mã hóa ground truth, hàm mất mát, giải mã dự đoán), one-stage và two-stage detector, backbone, anchor, label assignment.

**Ghi chú:** Slide không có đề bài chi tiết cho Practice 5. Nội dung dưới đây được diễn giải từ các slide liền trước, trang Practice 5 và các liên kết trong slide. Giảng viên có thể điều chỉnh phạm vi.

## 3. Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Giải thích vai trò của lớp tích chập, hàm kích hoạt, pooling, lớp fully connected trong CNN.
2. Xây dựng CNN bằng PyTorch và huấn luyện trên dữ liệu ảnh.
3. So sánh CNN với MLP về số tham số và độ chính xác.
4. Trình bày pipeline của object detection: mã hóa ground truth, hàm mất mát, giải mã dự đoán.
5. Phân biệt one-stage và two-stage detector.
6. Thực hành với một mô hình YOLO trên bộ dữ liệu object detection.

## 4. Yêu cầu chi tiết

### Phần A — Phân loại ảnh với CNN

#### 4.1. Dữ liệu

* Dùng CIFAR-10 (60.000 ảnh màu 32x32, 10 lớp) từ `torchvision.datasets.CIFAR10`.
* Nêu số ảnh, kích thước ảnh, số lớp, tỉ lệ chia train/validation/test.
* Ghi rõ transforms và giá trị chuẩn hóa đã dùng.

#### 4.2. Kiến trúc CNN

* Xây mạng bằng `nn.Module`, dùng `nn.Conv2d`, hàm kích hoạt (ReLU hoặc hàm khác), `nn.MaxPool2d`, `Flatten`, `nn.Linear`.
* Ghi rõ: số lớp tích chập, số filter, kernel size, padding, stride, số lớp pooling, số neuron lớp fully connected.
* Ghi rõ tổng số tham số.
* (Tùy chọn) Thêm BatchNorm hoặc Dropout và ghi rõ vị trí đặt.

#### 4.3. Huấn luyện

* Chọn hàm mất mát, optimizer, learning rate, batch size, số epoch.
* Theo dõi loss và accuracy trên train và validation theo từng epoch.
* Lưu checkpoint tốt nhất theo validation.

#### 4.4. Đánh giá và so sánh

* Báo cáo accuracy trên tập test.
* (Tùy chọn) Confusion matrix và precision/recall/F1 theo lớp.
* So sánh với mô hình MLP ở Lab 01 trên cùng dữ liệu (hoặc MLP do sinh viên tự huấn luyện). Lập bảng: số tham số, thời gian huấn luyện, test accuracy.

#### 4.5. Trực quan hóa

* Đồ thị loss và accuracy theo epoch.
* Một số ảnh test kèm nhãn thật và nhãn dự đoán.
* (Khuyến khích) Một vài feature map hoặc bộ lọc của lớp tích chập đầu tiên.

### Phần B — Object detection

#### 4.6. Tìm hiểu lý thuyết

Trình bày ngắn gọn trong báo cáo:

* Bốn thành phần của hệ thống object detection: object detection model, ground truth encoding, loss function, model prediction decoding.
* One-stage detector và two-stage detector: khác biệt, ưu điểm, nhược điểm.
* Backbone thường dùng (ví dụ: VGG, ResNet, MobileNet, CSPNet, EfficientNet).
* Khái niệm anchor và label assignment.

#### 4.7. Thực hành với YOLO

* Chọn một bộ dữ liệu object detection (ví dụ: bộ dữ liệu do lớp cung cấp, một bộ dữ liệu công khai có nhãn bounding box).
* Ghi rõ tên bộ dữ liệu, nguồn, số ảnh, số lớp, tỉ lệ chia dữ liệu.
* Huấn luyện hoặc dùng mô hình YOLO pretrained (ví dụ: YOLOv8) trên bộ dữ liệu. Ghi rõ phiên bản thư viện và mô hình.
* Nêu các tham số huấn luyện chính: kích thước ảnh, batch size, số epoch, learning rate.
* Đánh giá bằng các chỉ số phát hiện đối tượng (ví dụ: mAP@0.5, mAP@0.5:0.95, precision, recall).
* Hiển thị một số ảnh có bounding box dự đoán và nhận xét các trường hợp sai.

## 5. Sản phẩm cần nộp

1. Mã nguồn Python hoặc notebook cho phần A và phần B.
2. Báo cáo: kiến trúc CNN, siêu tham số, bảng so sánh CNN với MLP, phần lý thuyết object detection, kết quả YOLO, nhận xét.
3. Biểu đồ loss/accuracy, ảnh dự đoán, ảnh bounding box.
4. Checkpoint hoặc trọng số mô hình (hoặc link tới mô hình đã lưu).

## 6. Tiêu chí nghiệm thu

* Phần A: CNN chạy được từ đầu đến cuối, có kết quả trên tập test và bảng so sánh với MLP.
* Phần A: báo cáo ghi rõ kiến trúc, số tham số, siêu tham số.
* Phần B: có phần tóm tắt lý thuyết object detection dựa trên Chương 5 Part 2.
* Phần B: có kết quả huấn luyện hoặc đánh giá YOLO kèm chỉ số đánh giá và ảnh minh họa.
* Không dùng tập test trong quá trình chọn mô hình.

## 7. Câu hỏi thảo luận

1. Vì sao CNN phù hợp với ảnh hơn MLP?
2. Parameter sharing và translation invariance của CNN đạt được nhờ đâu?
3. Pooling làm giảm gì và đánh đổi điều gì?
4. One-stage và two-stage detector khác nhau ở điểm nào?
5. Anchor là gì và ảnh hưởng thế nào đến kết quả phát hiện đối tượng?
6. Vì sao bài toán nhỏ thường bắt đầu từ mô hình pretrained (transfer learning)?

## 8. Tài liệu tham khảo

* Object Detection From Scratch in PyTorch: https://github.com/christopherbate/ObjectDetectionFromScratch
* PyTorch CIFAR-10 tutorial: https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html
* ResNet: https://pytorch.org/hub/pytorch_vision_resnet/
* DenseNet: https://github.com/pytorch/vision/blob/main/torchvision/models/densenet.py

## 9. Quan hệ tài liệu

* [README.md](README.md): tóm tắt lab.
* [Presentation Lab 04](../../presentations/presentation_lab_04.md): đề cương trình bày.
* Nguồn đề bài: `Tài liệu DL/Chapter 5 - CNNs_Part1.pdf`, trang Practice 5; `Tài liệu DL/Chapter 5 - CNNs (part2) - Object_Detection_Survey.pptx.pdf`.
