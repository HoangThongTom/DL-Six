# Lab 01 — Phân loại FashionMNIST với PyTorch

Lab đầu tiên của môn Học Sâu. Mục đích là đi hết một quy trình PyTorch hoàn chỉnh trên bài toán phân loại ảnh đơn giản, từ nạp dữ liệu đến lưu mô hình.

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
| Lab | Lab 01 |
| Chương | Chương 2 — Artificial Neural Networks |
| Practice | Practice 1 — PyTorch FashionMNIST Classification |
| Bài toán | Phân loại ảnh đa lớp (10 lớp) |
| Dữ liệu | FashionMNIST (60.000 ảnh train, 10.000 ảnh test, 28x28, ảnh xám) |
| Công cụ | Python, PyTorch, torchvision |
| Notebook | `fashionmnist_pytorch.ipynb` (trống, chưa có mã nguồn) |
| Nguồn đề | `Tài liệu DL/Chapter 2 - ARTIFICIAL NEURAL NETWORKS.pdf`, trang Practice 1 |
| Đề bài đầy đủ | [description_lab_01.md](description_lab_01.md) |
| Presentation | [presentation_lab_01.md](presentation_lab_01.md) |

## Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Tạo và xử lý tensor trong PyTorch.
2. Dùng `Dataset`, `DataLoader` và `transforms` để nạp và tiền xử lý dữ liệu.
3. Xây dựng mạng nơ ron bằng `nn.Module`, gồm `__init__` và `forward`.
4. Hiểu autograd và vòng cập nhật trọng số: `zero_grad`, `backward`, `step`.
5. Viết vòng huấn luyện và vòng đánh giá trên tập validation và test.
6. Lưu và nạp mô hình bằng `state_dict`.
7. Thí nghiệm siêu tham số và trực quan hóa kết quả.

## Kiến thức nền cần nắm

* Cấu trúc một mạng nơ ron nhiều lớp: lớp vào, lớp ẩn, lớp ra, hàm kích hoạt.
* Lan truyền xuôi và lan truyền ngược.
* Hàm mất mát cho phân loại đa lớp và cách chọn optimizer.
* Khái niệm epoch, batch, learning rate.
* Vai trò của tập train, validation và test.

## Nội dung đề bài

1. **Learn:** học các thành phần PyTorch: Tensors, Datasets/DataLoaders, Transforms, Model Building, Autograd, Optimization, Model Saving/Loading.
2. **Implement:** nạp FashionMNIST, áp dụng transforms, xây dựng mạng nơ ron, viết vòng huấn luyện (forward, loss, backward, optimize), đánh giá độ chính xác, lưu và nạp mô hình.
3. **Tasks:** thí nghiệm với mạng và siêu tham số, trực quan hóa loss, hiển thị ảnh dự đoán so với ảnh thật.
4. **Deliver:** mã nguồn Python, báo cáo ngắn, đồ thị loss, ảnh minh họa dự đoán.
5. **Use:** tài liệu và hướng dẫn của PyTorch.

Yêu cầu chi tiết từng bước (chia dữ liệu, chuẩn hóa, kiến trúc, tham số huấn luyện, thí nghiệm, trực quan hóa) nằm trong [description_lab_01.md](description_lab_01.md).

## Dữ liệu

* Bộ dữ liệu: FashionMNIST, 10 lớp áo quần và phụ kiện.
* Kích thước: 60.000 ảnh train, 10.000 ảnh test, ảnh xám 28x28.
* Thư mục local: `data/FashionMNIST/raw/` gồm 4 file `.gz` (và 4 file idx đã giải nén).
* Tải từ Google Drive: [lab01-fashionmnist](https://drive.google.com/drive/folders/1Ewn5sdoIeIny7tRi2C3jv1JWIWeRrxcW).
* Nguồn gốc: `https://ossci-datasets.s3.amazonaws.com/mnist/`.
* Cách dùng: đặt 4 file `.gz` vào `data/FashionMNIST/raw/`, giữ đúng tên file.

## Các bước thực hiện

1. Nạp dữ liệu, nêu số ảnh, kích thước ảnh, số lớp, tên lớp, số ảnh mỗi lớp.
2. Chia train / validation / test, ghi rõ tỉ lệ và seed.
3. Viết transforms: chuyển sang tensor, chuẩn hóa, ghi rõ mean và std.
4. Xây mô hình bằng `nn.Module`, mô tả kiến trúc và số tham số.
5. Chọn hàm mất mát và optimizer, ghi rõ siêu tham số.
6. Viết vòng huấn luyện và vòng đánh giá, theo dõi loss và accuracy theo epoch.
7. Chọn mô hình tốt nhất theo validation, lưu checkpoint.
8. Nạp lại checkpoint để kiểm tra.
9. Chạy ít nhất 3 cấu hình khác nhau, mỗi lần chỉ đổi một yếu tố.
10. Vẽ đồ thị loss và hiển thị ảnh dự đoán so với nhãn thật.

## Sản phẩm cần nộp

| Sản phẩm | Nơi đặt |
| --- | --- |
| Notebook hoặc mã nguồn chạy được | `fashionmnist_pytorch.ipynb` |
| Báo cáo ngắn | `report/index.html` và `report/assets/` |
| Đồ thị loss theo epoch | `output/` |
| Ảnh dự đoán so với nhãn thật | `output/` |
| Checkpoint mô hình tốt nhất | `output/` |

## Tiêu chí nghiệm thu

* Mã nguồn chạy được từ đầu đến cuối, không lỗi.
* Có đủ các bước: nạp dữ liệu, transforms, xây mô hình, vòng huấn luyện, đánh giá, lưu/nạp mô hình.
* Có ít nhất 3 cấu hình được so sánh và có bảng kết quả.
* Có đồ thị loss và ảnh dự đoán so với nhãn thật.
* Báo cáo ghi rõ mọi siêu tham số và cách chia dữ liệu.
* Không dùng tập test trong quá trình chọn mô hình.

## Câu hỏi thảo luận

1. `DataLoader` giúp gì so với việc lặp thủ công qua dữ liệu?
2. Vì sao cần `optimizer.zero_grad()` trước mỗi bước cập nhật?
3. Chuẩn hóa ảnh ảnh hưởng thế nào đến tốc độ và độ ổn định của huấn luyện?
4. Dấu hiệu nào cho thấy mô hình bị overfitting trên đồ thị loss?
5. Vì sao phải đánh giá trên tập test chỉ một lần ở cuối?

## Tài liệu tham khảo

* PyTorch basics: https://pytorch.org/tutorials/beginner/basics/intro.html
* FashionMNIST: https://github.com/zalandoresearch/fashion-mnist
* [Đề bài chi tiết](description_lab_01.md)
* [Presentation](presentation_lab_01.md)

## Cấu trúc thư mục

```text
lab01/
├── README.md
├── description_lab_01.md
├── presentation_lab_01.md
├── fashionmnist_pytorch.ipynb
├── data/                 # FashionMNIST (không đưa vào Git)
├── report/
│   ├── index.html
│   └── assets/
└── output/               # kết quả thực nghiệm (đưa vào Git)
```

## Trạng thái

Đề bài đã có. Notebook trống. Báo cáo là khung trang. Chưa có kết quả thực nghiệm.
