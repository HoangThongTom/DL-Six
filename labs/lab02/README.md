# Lab 02 — Transfer learning và fine-tuning mô hình pretrained

| Nội dung | Mô tả |
| --- | --- |
| Chương | Chương 3 — Training Deep Neural Networks |
| Practice | Practice 2 — Hands-on practice with pre-trained neural network architectures |
| Dữ liệu | CIFAR-10 (ví dụ trong slide) hoặc bộ dữ liệu khác do giảng viên cho |
| Công cụ | Python, PyTorch, torchvision, TensorBoard |
| Trạng thái | Đề bài |

## Mục tiêu

Làm quen với mô hình pretrained trong `torchvision.models`. Biết thay lớp phân loại cuối, đóng băng hoặc mở băng một số lớp, và huấn luyện lại (transfer learning, fine-tuning) cho một bài toán mới.

## Nội dung đề bài

1. Thử nghiệm với các mô hình pretrained khác nhau (VGG, DenseNet, ...).
2. Điều chỉnh siêu tham số: learning rate, batch size, ...
3. Dùng TensorBoard để theo dõi quá trình huấn luyện.

Thực hiện theo 7 bước trong slide: cài môi trường, nạp mô hình pretrained, khám phá kiến trúc, thay lớp cuối và đóng băng/mở băng lớp, chuẩn bị dữ liệu, huấn luyện, đánh giá trên tập test.

## Sản phẩm cần nộp

* Mã nguồn hoặc notebook chạy được.
* Báo cáo: kiến trúc, chiến lược đóng băng/mở băng, siêu tham số, bảng so sánh.
* Ảnh chụp TensorBoard minh họa quá trình huấn luyện.
* Checkpoint mô hình tốt nhất.

## Tài liệu

* [Đề bài chi tiết](description_lab_02.md)
* [Presentation](../../presentations/presentation_lab_02.md)
* TensorBoard tutorial: https://pytorch.org/tutorials/intermediate/tensorboard_tutorial.html

## File code

* `transfer_finetune.ipynb`: notebook cua lab. Hien chi co ghi chu, chua co ma nguon.
