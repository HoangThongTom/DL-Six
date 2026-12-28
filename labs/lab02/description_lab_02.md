# Description — Lab 02: Transfer learning và fine-tuning mô hình pretrained

## 1. Thông tin chung

| Nội dung | Mô tả |
| --- | --- |
| Lab | Lab 02 |
| Chương | Chương 3 — Training Deep Neural Networks |
| Practice | Practice 2 — Hands-on practice with pre-trained neural network architectures |
| Bài toán | Phân loại ảnh bằng mô hình pretrained |
| Dữ liệu | CIFAR-10 (ví dụ trong slide) hoặc bộ dữ liệu khác theo quy định của lớp |
| Công cụ | Python, PyTorch, torchvision, TensorBoard |
| Hình thức | Theo quy định của lớp (cá nhân hoặc nhóm) |

## 2. Đề bài gốc

Trích nguyên văn từ slide Chương 3, trang **Practice 2**:

> **Practice 2 - Hands-on practice with pre-trained neural network architectures**
>
> **Exercises:**
> 1) Experiment with different pre-trained models (VGG, DenseNet, etc.).
> 2) Adjust the hyperparameters (learning rate, batch size, etc.).
> 3) Use TensorBoard to monitor the training process.
>
> **Objective:**
> * Become familiar with loading and using pre-trained models from torchvision.models.
> * Understand how to adapt and fine-tune models for specific tasks.
>
> **Steps:**
> 1. **Environment Setup:** Ensure you have PyTorch and torchvision installed. If not, install them using: pip install torch torchvision
> 2. **Load a Pre-trained Model:** torchvision.models provides various pre-trained models like ResNet, VGG, DenseNet, etc. pretrained=True loads weights pre-trained on the ImageNet dataset.
> 3. **Explore the Model Architecture:** Print the model to examine its structure. Identify the layers and parameters of the model.
> 4. **Adapt the Model for a Specific Task:** Typically, the final layer of a pre-trained model (the classification layer) needs to be replaced to match the number of classes in your dataset. You can freeze earlier layers to prevent them from updating weights during retraining (transfer learning). Or you can unfreeze a few of the final layers to fine-tune the model.
> 5. **Prepare the Data:** Load and prepare your dataset. Use torchvision.transforms to preprocess the data. Use torch.utils.data.DataLoader to create data batches.
> 6. **Train the Model:** Define the loss function and optimizer. Write the training loop to train the model on your dataset.
> 7. **Evaluate the Model:** Evaluate the model's performance on a test dataset.
>
> Example (using the CIFAR-10 dataset): [ví dụ nằm trong slide]

## 3. Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Nạp mô hình pretrained từ `torchvision.models` với trọng số ImageNet.
2. Đọc và mô tả kiến trúc mô hình: các lớp, số tham số, lớp phân loại cuối.
3. Thay lớp phân loại cuối để khớp số lớp của bài toán mới.
4. Phân biệt transfer learning (đóng băng các lớp đầu) và fine-tuning (mở băng một số lớp cuối).
5. Huấn luyện và đánh giá mô hình trên dữ liệu mới.
6. Theo dõi quá trình huấn luyện bằng TensorBoard.

## 4. Yêu cầu chi tiết

### 4.1. Môi trường

* Dùng Python, PyTorch, torchvision, TensorBoard. Ghi rõ phiên bản đã cài.
* Ghi rõ thiết bị huấn luyện: CPU hoặc GPU.

### 4.2. Dữ liệu

* Dùng CIFAR-10 (ví dụ trong slide) hoặc bộ dữ liệu khác do lớp quy định. Ghi rõ tên bộ dữ liệu.
* Nêu thông tin cơ bản: số ảnh, kích thước ảnh, số lớp, tỉ lệ chia train/validation/test.
* Ghi rõ kích thước ảnh đầu vào sau tiền xử lý và cách chuẩn hóa.
* Dùng `torchvision.transforms` và `DataLoader`.

### 4.3. Mô hình

* Chọn ít nhất 2 kiến trúc pretrained khác nhau (ví dụ: ResNet18, VGG16, DenseNet121, MobileNet). Ghi rõ tên mô hình.
* In cấu trúc mô hình và ghi lại: các lớp chính, lớp phân loại cuối, tổng số tham số, số tham số được huấn luyện.
* Thay lớp phân loại cuối cho phù hợp với số lớp của dữ liệu.
* Ghi rõ chiến lược:
  * Đóng băng toàn bộ các lớp pretrained, chỉ huấn luyện lớp phân loại mới (transfer learning), hoặc
  * Mở băng một số lớp cuối và huấn luyện lại cùng lớp phân loại (fine-tuning).
* (Tùy chọn) So sánh thêm với mô hình huấn luyện từ đầu (không dùng trọng số pretrained).

### 4.4. Huấn luyện

* Chọn hàm mất mát và optimizer. Ghi rõ learning rate, batch size, số epoch, weight decay (nếu có).
* Dùng learning rate nhỏ hơn khi fine-tuning, theo hướng dẫn trong Chương 3 và Chương 4.
* Ghi lại loss và accuracy trên train và validation theo từng epoch.
* Lưu checkpoint tốt nhất theo validation.
* Chọn mô hình cuối dựa trên validation, không dựa trên test.

### 4.5. Thí nghiệm

* Thực hiện ít nhất 3 cấu hình. Ví dụ: hai kiến trúc khác nhau, hai mức mở băng khác nhau, hai learning rate khác nhau.
* Mỗi lần so sánh chỉ đổi một yếu tố.
* Lập bảng so sánh: mô hình, chiến lược đóng băng/mở băng, siêu tham số, thời gian huấn luyện, validation accuracy, test accuracy.

### 4.6. Đánh giá

* Báo cáo accuracy trên tập test cho từng cấu hình.
* (Tùy chọn) Confusion matrix và precision/recall/F1 theo lớp.
* So sánh kết quả transfer learning và fine-tuning. Giải thích khác biệt.

### 4.7. TensorBoard

* Ghi log loss và accuracy của train/validation vào TensorBoard bằng `SummaryWriter`.
* Ghi ít nhất một log learning rate theo bước hoặc theo epoch.
* Chụp ảnh màn hình TensorBoard làm minh chứng trong báo cáo.
* Ghi rõ lệnh chạy TensorBoard.

## 5. Sản phẩm cần nộp

1. Mã nguồn Python hoặc notebook chạy được từ đầu đến cuối.
2. Báo cáo: kiến trúc các mô hình, chiến lược đóng băng/mở băng, siêu tham số, bảng so sánh, nhận xét.
3. Ảnh chụp TensorBoard minh họa quá trình huấn luyện.
4. Checkpoint mô hình tốt nhất.

## 6. Tiêu chí nghiệm thu

* Mã nguồn chạy được từ đầu đến cuối, không lỗi.
* Nạp được ít nhất 2 mô hình pretrained và in được cấu trúc mô hình.
* Có thay lớp phân loại cuối và ghi rõ chiến lược đóng băng/mở băng.
* Có bảng so sánh ít nhất 3 cấu hình với learning rate và batch size khác nhau.
* Có log TensorBoard và ảnh chụp minh chứng.
* Báo cáo ghi rõ phiên bản thư viện và thiết bị huấn luyện.

## 7. Câu hỏi thảo luận

1. Transfer learning khác fine-tuning ở điểm nào?
2. Vì sao cần thay lớp phân loại cuối khi dùng mô hình pretrained trên ImageNet?
3. Khi dữ liệu mới nhỏ, nên đóng băng nhiều lớp hay ít lớp? Vì sao?
4. Vì sao nên dùng learning rate nhỏ khi fine-tuning?
5. TensorBoard giúp phát hiện overfitting và vanishing gradient như thế nào?

## 8. Tài liệu tham khảo

* TensorBoard tutorial: https://pytorch.org/tutorials/intermediate/tensorboard_tutorial.html
* torchvision models: https://pytorch.org/vision/stable/models.html
* CIFAR-10: https://www.cs.toronto.edu/~kriz/cifar.html

## 9. Quan hệ tài liệu

* [README.md](README.md): tóm tắt lab.
* [Presentation Lab 02](../../presentations/presentation_lab_02.md): đề cương trình bày.
* Nguồn đề bài: `Tài liệu DL/Chapter 3 - TRAINING DEEP NEURAL NETWORKS (1)-2.pdf`, trang Practice 2.
