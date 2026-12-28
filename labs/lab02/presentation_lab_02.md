# Presentation — Lab 02: Transfer learning và fine-tuning mô hình pretrained

## 1. Thông tin

| Nội dung | Mô tả |
| --- | --- |
| Chương nền | Chương 3 — Training Deep Neural Networks |
| Đề bài | [description_lab_02.md](../labs/lab02/description_lab_02.md) |
| Thời lượng | 10-15 phút trình bày, 5 phút hỏi đáp |
| Hình thức | Slide trình bày trước lớp |

## 2. Mục tiêu buổi trình bày

1. Giới thiệu bài toán phân loại ảnh trên dữ liệu mới với mô hình pretrained.
2. Tóm tắt kiến thức nền: vòng huấn luyện, validation, TensorBoard, transfer learning, fine-tuning.
3. Trình bày đề bài, kế hoạch thí nghiệm và sản phẩm cần nộp.

## 3. Phân bổ thời gian

| Phần | Nội dung | Thời lượng |
| --- | --- | --- |
| 1 | Giới thiệu và đặt vấn đề | 1-2 phút |
| 2 | Kiến thức nền Chương 3 | 3 phút |
| 3 | Đề bài và các bước thực hiện | 2 phút |
| 4 | Dữ liệu và tiền xử lý | 2 phút |
| 5 | Mô hình, chiến lược đóng băng/mở băng | 3 phút |
| 6 | Kế hoạch thí nghiệm và đánh giá | 2 phút |
| 7 | Kết luận, tài liệu, Q&A | 2 phút |

## 4. Đề cương slide

| Slide | Tiêu đề | Nội dung cần trình bày | Nguồn |
| --- | --- | --- | --- |
| 1 | Trang bìa | Tên lab, tên nhóm, thành viên, ngày trình bày | — |
| 2 | Đặt vấn đề | Vì sao không huấn luyện từ đầu khi dữ liệu nhỏ; lợi ích của mô hình pretrained | Chương 3, Chương 4 |
| 3 | Mục tiêu lab | Tóm tắt Practice 2: Exercises, Objective, Steps | Chương 3, Practice 2 |
| 4 | Quy trình huấn luyện PyTorch | Dataset/DataLoader; định nghĩa mô hình; loss và optimizer; vòng huấn luyện; validation; lưu/nạp mô hình | Chương 3 |
| 5 | Validation | model.eval(), torch.no_grad(), model.train(); chọn mô hình tốt nhất; phát hiện overfitting | Chương 3 |
| 6 | TensorBoard | SummaryWriter; add_scalar, add_graph, add_image, add_histogram; cách chạy tensorboard | Chương 3 |
| 7 | Vấn đề gradient và regularization | Vanishing/exploding gradient; ReLU, gradient clipping, khởi tạo trọng số, BatchNorm; Dropout, L1/L2, early stopping | Chương 3 |
| 8 | Mô hình pretrained | torchvision.models; ImageNet; ResNet, VGG, DenseNet, MobileNet | Chương 3, Practice 2 |
| 9 | Adapt mô hình | Thay lớp phân loại cuối; đóng băng lớp đầu (transfer learning); mở băng lớp cuối (fine-tuning) | Chương 3, Chương 4 |
| 10 | Quy trình lab | 7 bước trong Practice 2 | Đề bài lab 02 |
| 11 | Cấu hình thí nghiệm dự kiến | Các mô hình sẽ so sánh; chiến lược đóng băng/mở băng; learning rate, batch size | Đề bài lab 02 |
| 12 | Đánh giá và sản phẩm | Accuracy trên test; bảng so sánh; ảnh TensorBoard; sản phẩm nộp | Đề bài lab 02 |
| 13 | Phân công và tiến độ | Việc của từng thành viên; mốc thời gian; rủi ro (thiếu GPU, thời gian huấn luyện) | — |
| 14 | Kết luận và tài liệu | Tóm tắt; tài liệu tham khảo; lời cảm ơn; Q&A | — |

## 5. Ghi chú trình bày

* Slide 4-7 trình bày lý thuyết từ Chương 3; liên hệ với Lab 01 (vòng huấn luyện đã làm).
* Slide 11 nêu kế hoạch, không ghi kết quả nếu lab chưa chạy.
* Khi lab đã có kết quả, thêm slide kết quả thật (bảng so sánh, ảnh TensorBoard) trước slide phân công.

## 6. Câu hỏi dự kiến

1. Transfer learning và fine-tuning khác nhau thế nào?
2. Vì sao cần thay lớp phân loại cuối?
3. Khi dữ liệu nhỏ, nên đóng băng bao nhiêu lớp? Vì sao?
4. Vì sao dùng learning rate nhỏ khi fine-tuning?
5. BatchNorm và Dropout hoạt động khác nhau thế nào ở chế độ train và eval?

Ghi chú: chuẩn bị câu trả lời dựa trên Chương 3 và Chương 4.

## 7. Checklist trước buổi trình bày

- [ ] Slide đúng thời lượng, không quá nhiều chữ.
- [ ] Có sơ đồ vòng huấn luyện và sơ đồ đóng băng/mở băng lớp.
- [ ] Có ảnh chụp TensorBoard (khi lab đã chạy).
- [ ] Ghi rõ phiên bản thư viện và thiết bị huấn luyện.
- [ ] Không ghi kết quả chưa có thật.
