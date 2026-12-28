# Description — Lab 01: Phân loại FashionMNIST với PyTorch

## 1. Thông tin chung

| Nội dung | Mô tả |
| --- | --- |
| Lab | Lab 01 |
| Chương | Chương 2 — Artificial Neural Networks |
| Practice | Practice 1 — PyTorch FashionMNIST Classification |
| Bài toán | Phân loại ảnh đa lớp (10 lớp) |
| Dữ liệu | FashionMNIST |
| Công cụ | Python, PyTorch, torchvision |
| Hình thức | Theo quy định của lớp (cá nhân hoặc nhóm) |

## 2. Đề bài gốc

Trích nguyên văn từ slide Chương 2, trang **Practice 1**:

> **Exercise: PyTorch FashionMNIST Classification**
>
> 1. **Learn:** Study PyTorch Tensors, Datasets/Loaders, Transforms, Model Building, Autograd, Optimization, and Model Saving/Loading.
> 2. **Implement:**
>    * Load FashionMNIST dataset.
>    * Apply transforms.
>    * Build a neural network.
>    * Create a training loop (forward, loss, backward, optimize).
>    * Evaluate model accuracy.
>    * Save and load the model.
> 3. **Tasks:**
>    * Experiment with network/hyperparameters.
>    * Visualize loss.
>    * Display predicted vs actual images.
> 4. **Deliver:** Python code, brief report, loss graphs, image displays.
> 5. **Use:** PyTorch docs/tutorials.

## 3. Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Tạo và xử lý tensor trong PyTorch.
2. Dùng `Dataset`, `DataLoader` và `torchvision.transforms` để nạp và tiền xử lý dữ liệu.
3. Xây dựng mạng nơ ron bằng `torch.nn.Module` với `__init__` và `forward`.
4. Hiểu autograd và vòng cập nhật trọng số: `zero_grad`, `backward`, `step`.
5. Viết vòng huấn luyện và vòng đánh giá trên tập validation/test.
6. Lưu và nạp mô hình bằng `state_dict`.
7. Thí nghiệm siêu tham số và trực quan hóa kết quả.

## 4. Yêu cầu chi tiết

### 4.1. Dữ liệu

* Dùng FashionMNIST từ `torchvision.datasets.FashionMNIST`.
* Nêu các thông tin cơ bản của dữ liệu: số ảnh, kích thước ảnh, số lớp, tên các lớp, số ảnh mỗi lớp.
* Chia dữ liệu thành train, validation, test. Ghi rõ tỉ lệ chia và seed. Không dùng test để chọn siêu tham số.
* Trình bày một vài ảnh mẫu kèm nhãn.

### 4.2. Tiền xử lý

* Dùng `transforms` để chuyển ảnh sang tensor.
* Chuẩn hóa ảnh (normalize). Ghi rõ giá trị mean và std đã dùng, và cách tính các giá trị đó.
* (Tùy chọn) Thử data augmentation và ghi rõ biến đổi nào được dùng.

### 4.3. Mô hình

* Xây dựng mạng nơ ron bằng `nn.Module`, gồm `__init__` và `forward`.
* Mô tả kiến trúc: số lớp, số neuron mỗi lớp, hàm kích hoạt, dropout (nếu có).
* Đầu vào là ảnh 28x28; đầu ra là vector 10 logits cho 10 lớp.
* Ghi rõ số tham số của mô hình.

### 4.4. Huấn luyện

* Chọn hàm mất mát phù hợp cho phân loại đa lớp và optimizer (ví dụ: SGD, Adam, RMSprop). Ghi rõ các siêu tham số.
* Viết vòng huấn luyện theo thứ tự: zero_grad, forward, tính loss, backward, step.
* Theo dõi loss và accuracy trên train và validation theo từng epoch.
* Chọn mô hình tốt nhất theo validation và lưu checkpoint (`state_dict`).
* Nạp lại checkpoint đã lưu và kiểm tra mô hình chạy đúng.

### 4.5. Thí nghiệm

* Thực hiện ít nhất 3 cấu hình khác nhau. Ví dụ: thay đổi số lớp hoặc số hidden units, learning rate, batch size, optimizer, hoặc thêm dropout.
* Mỗi lần so sánh chỉ đổi một yếu tố để giữ tính công bằng.
* Lập bảng so sánh: tên cấu hình, siêu tham số, số tham số, train accuracy, validation accuracy, test accuracy.

### 4.6. Đánh giá

* Báo cáo accuracy trên tập test cho mô hình tốt nhất.
* (Tùy chọn) Báo cáo confusion matrix, precision, recall, F1 theo từng lớp.
* Phân tích các lớp bị nhầm lẫn nhiều nhất.

### 4.7. Trực quan hóa

* Đồ thị loss theo epoch cho train và validation (có thể gộp chung một hình).
* (Khuyến khích) Đồ thị accuracy theo epoch.
* Hiển thị một số ảnh test: ảnh gốc, nhãn thật, nhãn dự đoán. Ghi rõ dự đoán đúng hay sai.

## 5. Sản phẩm cần nộp

1. Mã nguồn Python hoặc notebook chạy được từ đầu đến cuối.
2. Báo cáo ngắn: kiến trúc mô hình, siêu tham số, bảng kết quả, nhận xét.
3. Đồ thị loss (và accuracy nếu có).
4. Ảnh minh họa dự đoán so với nhãn thật.
5. Checkpoint mô hình tốt nhất.

## 6. Tiêu chí nghiệm thu

* Mã nguồn chạy được từ đầu đến cuối, không lỗi.
* Có đủ các bước: nạp dữ liệu, transforms, xây mô hình, vòng huấn luyện, đánh giá, lưu/nạp mô hình.
* Có ít nhất 3 cấu hình được so sánh và có bảng kết quả.
* Có đồ thị loss và ảnh dự đoán so với nhãn thật.
* Báo cáo ghi rõ mọi siêu tham số và cách chia dữ liệu.
* Không dùng tập test trong quá trình chọn mô hình.

## 7. Câu hỏi thảo luận

1. `DataLoader` giúp gì so với việc lặp thủ công qua dữ liệu?
2. Vì sao cần `optimizer.zero_grad()` trước mỗi bước cập nhật?
3. Chuẩn hóa ảnh ảnh hưởng thế nào đến tốc độ và độ ổn định của huấn luyện?
4. Dấu hiệu nào cho thấy mô hình bị overfitting trên đồ thị loss?
5. Vì sao phải đánh giá trên tập test chỉ một lần ở cuối?

## 8. Tài liệu tham khảo

* PyTorch basics tutorial: https://pytorch.org/tutorials/beginner/basics/intro.html
* FashionMNIST: https://github.com/zalandoresearch/fashion-mnist

## 9. Quan hệ tài liệu

* [README.md](README.md): tóm tắt lab.
* [Presentation Lab 01](../../presentations/presentation_lab_01.md): đề cương trình bày.
* Nguồn đề bài: `Tài liệu DL/Chapter 2 - ARTIFICIAL NEURAL NETWORKS.pdf`, trang Practice 1.
