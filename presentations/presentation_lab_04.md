# Presentation — Lab 04: CNN cho phân loại ảnh và object detection

## 1. Thông tin

| Nội dung | Mô tả |
| --- | --- |
| Chương nền | Chương 5 — CNNs (Part 1 và Part 2) |
| Đề bài | [description_lab_04.md](../labs/lab04/description_lab_04.md) |
| Thời lượng | 15 phút trình bày, 5 phút hỏi đáp |
| Hình thức | Slide trình bày trước lớp |

## 2. Mục tiêu buổi trình bày

1. Giới thiệu CNN và lý do CNN phù hợp với dữ liệu ảnh.
2. Tóm tắt các thành phần của CNN và các kiến trúc CNN nổi tiếng.
3. Giới thiệu bài toán object detection: one-stage, two-stage, anchor, label assignment.
4. Trình bày đề bài phần A, phần B và kế hoạch thực hiện.

## 3. Phân bổ thời gian

| Phần | Nội dung | Thời lượng |
| --- | --- | --- |
| 1 | Giới thiệu và đặt vấn đề | 1-2 phút |
| 2 | Kiến thức nền CNN (Part 1) | 4 phút |
| 3 | Phần A: phân loại ảnh với CNN | 3 phút |
| 4 | Kiến thức nền object detection (Part 2) | 3 phút |
| 5 | Phần B: thực hành YOLO | 2 phút |
| 6 | Kết luận, tài liệu, Q&A | 2 phút |

## 4. Đề cương slide

| Slide | Tiêu đề | Nội dung cần trình bày | Nguồn |
| --- | --- | --- | --- |
| 1 | Trang bìa | Tên lab, tên nhóm, thành viên, ngày trình bày | — |
| 2 | Đặt vấn đề | Vì sao MLP không phù hợp với ảnh: số chiều lớn, mất quan hệ không gian, không bất biến dịch chuyển | Chương 5 Part 1 |
| 3 | CNN là gì | Định nghĩa; ứng dụng; ưu điểm và nhược điểm | Chương 5 Part 1 |
| 4 | Kiến trúc CNN | Convolutional layer, activation, pooling, fully connected, normalization, dropout | Chương 5 Part 1 |
| 5 | Cách CNN học | Forward pass, loss, backpropagation, cập nhật trọng số | Chương 5 Part 1 |
| 6 | Kiến trúc CNN nổi tiếng | LeNet, AlexNet, VGG, GoogLeNet, ResNet, DenseNet, MobileNet, EfficientNet | Chương 5 Part 1 |
| 7 | Đề bài phần A | Xây dựng CNN bằng PyTorch cho CIFAR-10; so sánh với MLP; trực quan hóa | Practice 5, đề bài lab 04 |
| 8 | Kiến thức nền object detection | định nghĩa; bốn thành phần: mô hình, mã hóa ground truth, loss, giải mã dự đoán | Chương 5 Part 2 |
| 9 | One-stage và two-stage | Cách hoạt động; so sánh tốc độ và độ chính xác; backbone thường dùng | Chương 5 Part 2 |
| 10 | Anchor và label assignment | Anchor là gì; phân loại mẫu dương/âm; một số phương pháp label assignment | Chương 5 Part 2 |
| 11 | Đề bài phần B | Chọn bộ dữ liệu; huấn luyện hoặc dùng YOLO; đánh giá bằng mAP; hiển thị kết quả | Practice 5, đề bài lab 04 |
| 12 | Kế hoạch thí nghiệm và đánh giá | Cấu hình CNN sẽ thử; bộ dữ liệu object detection; chỉ số đánh giá; phân công | Đề bài lab 04 |
| 13 | Sản phẩm và kết luận | Danh sách sản phẩm nộp; tài liệu tham khảo; Q&A | — |

Ghi chú: bài trình bày dài (khoảng 13-16 slide). Có thể tách thành hai phần trình bày riêng: phần A (CNN) và phần B (object detection).

## 5. Ghi chú trình bày

* Slide 4-6 dùng hình minh họa cho convolution, pooling, residual block, dense block.
* Slide 7 và 11 nêu yêu cầu và kế hoạch, không ghi kết quả nếu lab chưa chạy.
* Khi lab đã có kết quả, thêm slide kết quả thật (bảng so sánh CNN/MLP, ảnh bounding box, mAP) trước slide kết luận.

## 6. Câu hỏi dự kiến

1. Parameter sharing trong CNN giúp giảm gì?
2. Pooling có tác dụng gì? Có thể bỏ pooling không?
3. Residual connection giải quyết vấn đề gì trong mạng rất sâu?
4. One-stage và two-stage detector khác nhau thế nào?
5. Anchor box ảnh hưởng thế nào đến kết quả phát hiện?
6. mAP là gì?

Ghi chú: chuẩn bị câu trả lời dựa trên Chương 5 Part 1 và Part 2.

## 7. Checklist trước buổi trình bày

- [ ] Slide đúng thời lượng, không quá nhiều chữ.
- [ ] Có hình minh họa convolution, pooling, kiến trúc CNN, sơ đồ object detection.
- [ ] Ghi rõ bộ dữ liệu, mô hình và chỉ số đánh giá dự kiến.
- [ ] Ghi rõ nguồn ảnh và tài liệu tham khảo.
- [ ] Không ghi kết quả chưa có thật.
