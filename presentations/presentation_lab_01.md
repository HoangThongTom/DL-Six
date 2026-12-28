# Presentation — Lab 01: Phân loại FashionMNIST với PyTorch

## 1. Thông tin

| Nội dung | Mô tả |
| --- | --- |
| Chương nền | Chương 1 (mở đầu) và Chương 2 — Artificial Neural Networks |
| Đề bài | [description_lab_01.md](../labs/lab01/description_lab_01.md) |
| Thời lượng | 10-15 phút trình bày, 5 phút hỏi đáp |
| Hình thức | Slide trình bày trước lớp |

## 2. Mục tiêu buổi trình bày

1. Giới thiệu bài toán phân loại ảnh FashionMNIST.
2. Tóm tắt kiến thức nền: mạng nơ ron, lan truyền xuôi, lan truyền ngược, hàm mất mát, hàm kích hoạt.
3. Trình bày quy trình PyTorch dùng trong lab.
4. Trình bày đề bài, kế hoạch thí nghiệm và sản phẩm cần nộp.

## 3. Phân bổ thời gian

| Phần | Nội dung | Thời lượng |
| --- | --- | --- |
| 1 | Giới thiệu và đặt vấn đề | 1-2 phút |
| 2 | Kiến thức nền Chương 1 và Chương 2 | 3 phút |
| 3 | Đề bài và yêu cầu | 2 phút |
| 4 | Dữ liệu và tiền xử lý | 2 phút |
| 5 | Mô hình, huấn luyện, đánh giá dự kiến | 3 phút |
| 6 | Kế hoạch thí nghiệm và phân công | 2 phút |
| 7 | Kết luận, tài liệu, Q&A | 2 phút |

## 4. Đề cương slide

| Slide | Tiêu đề | Nội dung cần trình bày | Nguồn |
| --- | --- | --- | --- |
| 1 | Trang bìa | Tên lab, tên nhóm, thành viên, ngày trình bày | — |
| 2 | Đặt vấn đề | Deep learning là gì; phân loại ảnh là bài toán gì; vì sao chọn FashionMNIST | Chương 1 |
| 3 | Mục tiêu lab | Tóm tắt Practice 1: Learn, Implement, Tasks, Deliver | Chương 2, Practice 1 |
| 4 | Dữ liệu FashionMNIST | Số ảnh, kích thước 28x28, 10 lớp, ý nghĩa các lớp, chia train/validation/test | Chương 1, Chương 2 |
| 5 | Mạng nơ ron và MLP | Input layer, hidden layer, output layer; neuron, weight, bias, activation; MLP | Chương 2 |
| 6 | Lan truyền xuôi và lan truyền ngược | Forward pass; tính loss; backward pass; cập nhật trọng số; vai trò learning rate | Chương 2 |
| 7 | Hàm mất mát và hàm kích hoạt | Cross-entropy, MSE; ReLU, Sigmoid, Tanh, Softmax; khi nào dùng mỗi loại | Chương 2 |
| 8 | Quy trình PyTorch | Tensors; Dataset/DataLoader; Transforms; nn.Module; autograd; optimization loop; save/load | Chương 2, Chương 3 |
| 9 | Quy trình lab | Sơ đồ các bước: nạp dữ liệu -> transforms -> mô hình -> huấn luyện -> đánh giá -> lưu/nạp | Đề bài lab 01 |
| 10 | Cấu hình thí nghiệm dự kiến | Các yếu tố sẽ thay đổi (số lớp, hidden units, learning rate, batch size, optimizer); cách so sánh công bằng | Đề bài lab 01 |
| 11 | Đánh giá | Accuracy trên test; confusion matrix; phân tích lớp bị nhầm | Chương 2 |
| 12 | Trực quan hóa và sản phẩm | Đồ thị loss; ảnh dự đoán so với nhãn thật; danh sách sản phẩm nộp | Đề bài lab 01 |
| 13 | Phân công và tiến độ | Việc của từng thành viên; mốc thời gian; rủi ro | — |
| 14 | Kết luận và tài liệu | Tóm tắt; tài liệu tham khảo; lời cảm ơn; Q&A | — |

## 5. Ghi chú trình bày

* Slide 5-7 chỉ trình bày lý thuyết từ Chương 2, không đi sâu vào công thức biến đổi nếu lớp chưa học.
* Slide 10 nêu kế hoạch thí nghiệm, không ghi kết quả nếu lab chưa chạy.
* Khi lab đã có kết quả, thêm 2-3 slide kết quả thật (bảng so sánh, đồ thị loss, ảnh dự đoán) trước slide phân công.

## 6. Câu hỏi dự kiến

1. Vì sao dùng DataLoader thay vì lặp qua toàn bộ dữ liệu?
2. Autograd tính gradient như thế nào?
3. Vì sao `zero_grad()` là bắt buộc?
4. Khi nào dùng Sigmoid, khi nào dùng Softmax ở lớp đầu ra?
5. Dấu hiệu overfitting trên đồ thị loss là gì?

Ghi chú: chuẩn bị câu trả lời dựa trên Chương 2 và Chương 3. Không ghi lời giải vào repo.

## 7. Checklist trước buổi trình bày

- [ ] Slide đúng thời lượng, không quá nhiều chữ.
- [ ] Có hình minh họa cho mạng nơ ron, lan truyền xuôi/ngược.
- [ ] Số liệu dữ liệu đã kiểm tra lại từ nguồn.
- [ ] Đã tập trình bày và canh thời gian.
- [ ] Ghi rõ nguồn ảnh và tài liệu tham khảo.
- [ ] Không ghi kết quả chưa có thật.
