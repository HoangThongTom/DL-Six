# Lab 02 — Transfer learning và fine-tuning mô hình pretrained

Lab này dùng mô hình đã huấn luyện trên ImageNet có sẵn trong `torchvision.models`, thay lớp phân loại cuối và huấn luyện lại cho bài toán mới. Trọng tâm là hiểu khác biệt giữa đóng băng lớp (transfer learning) và mở băng lớp cuối (fine-tuning), cùng cách theo dõi quá trình huấn luyện bằng TensorBoard.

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
| Lab | Lab 02 |
| Chương | Chương 3 — Training Deep Neural Networks |
| Practice | Practice 2 — Hands-on practice with pre-trained neural network architectures |
| Bài toán | Phân loại ảnh bằng mô hình pretrained |
| Dữ liệu | CIFAR-10 (ví dụ trong slide), hoặc bộ dữ liệu khác do lớp quy định |
| Công cụ | Python, PyTorch, torchvision, TensorBoard |
| Notebook | `transfer_finetune.ipynb` (trống, chưa có mã nguồn) |
| Nguồn đề | `Tài liệu DL/Chapter 3 - TRAINING DEEP NEURAL NETWORKS (1)-2.pdf`, trang Practice 2 |
| Đề bài đầy đủ | [description_lab_02.md](description_lab_02.md) |
| Presentation | [presentation_lab_02.md](presentation_lab_02.md) |

## Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Nạp mô hình pretrained từ `torchvision.models` với trọng số ImageNet.
2. Đọc và mô tả kiến trúc mô hình: các lớp, số tham số, lớp phân loại cuối.
3. Thay lớp phân loại cuối cho khớp số lớp của bài toán mới.
4. Phân biệt transfer learning (đóng băng lớp đầu) và fine-tuning (mở băng lớp cuối).
5. Huấn luyện và đánh giá mô hình trên dữ liệu mới.
6. Theo dõi quá trình huấn luyện bằng TensorBoard.

## Kiến thức nền cần nắm

* Vòng huấn luyện PyTorch và vai trò của tập validation.
* Khái niệm overfitting, regularization, learning rate.
* Transfer learning và fine-tuning khác nhau ở phần nào của mô hình.
* Cách TensorBoard ghi và hiển thị loss, accuracy, learning rate.

## Nội dung đề bài

1. Thử nghiệm với các mô hình pretrained khác nhau (VGG, DenseNet, ...).
2. Điều chỉnh siêu tham số: learning rate, batch size, ...
3. Dùng TensorBoard để theo dõi quá trình huấn luyện.

Bảy bước trong slide:

1. Cài môi trường: PyTorch và torchvision.
2. Nạp mô hình pretrained với `pretrained=True` (trọng số ImageNet).
3. Khám phá kiến trúc: in mô hình, xác định các lớp và tham số.
4. Điều chỉnh mô hình: thay lớp phân loại cuối, đóng băng lớp đầu hoặc mở băng vài lớp cuối.
5. Chuẩn bị dữ liệu: transforms và `DataLoader`.
6. Huấn luyện: hàm mất mát, optimizer, vòng huấn luyện.
7. Đánh giá trên tập test.

Yêu cầu chi tiết (số kiến trúc tối thiểu, bảng so sánh, log TensorBoard) nằm trong [description_lab_02.md](description_lab_02.md).

## Dữ liệu

* Bộ dữ liệu: CIFAR-10, 60.000 ảnh màu 32x32, 10 lớp (50.000 train, 10.000 test).
* Thư mục local: `data/cifar-10-batches-py/` (đã giải nén) và `data/cifar-10-python.tar.gz`.
* Tải từ Google Drive: [lab02-cifar10](https://drive.google.com/drive/folders/1bLUMefmOvQzrlfaS0otV9HQvYjZhjrhQ) (chỉ có file nén).
* Nguồn gốc: `https://data.brainchip.com/dataset-mirror/cifar10/cifar-10-python.tar.gz`.
* Cách dùng: giải nén file `.tar.gz` vào `data/` để có thư mục `cifar-10-batches-py/`.
* Nếu lớp cho bộ dữ liệu khác, ghi rõ tên, nguồn và số lớp trong báo cáo.

## Các bước thực hiện

1. Ghi lại phiên bản PyTorch, torchvision, TensorBoard và thiết bị huấn luyện (CPU/GPU).
2. Nạp dữ liệu, chia train / validation / test, ghi rõ tỉ lệ.
3. Chọn ít nhất 2 kiến trúc pretrained. In cấu trúc, ghi số tham số và lớp phân loại cuối.
4. Thay lớp phân loại cuối theo số lớp của dữ liệu.
5. Chọn chiến lược: đóng băng toàn bộ lớp pretrained, hoặc mở băng vài lớp cuối.
6. Chọn hàm mất mát, optimizer, learning rate, batch size, số epoch, weight decay.
7. Ghi log loss và accuracy của train/validation vào TensorBoard.
8. Huấn luyện, lưu checkpoint tốt nhất theo validation.
9. Chạy ít nhất 3 cấu hình, mỗi lần chỉ đổi một yếu tố.
10. Đánh giá trên tập test, lập bảng so sánh và nhận xét.

## Sản phẩm cần nộp

| Sản phẩm | Nơi đặt |
| --- | --- |
| Notebook hoặc mã nguồn chạy được | `transfer_finetune.ipynb` |
| Báo cáo: kiến trúc, chiến lược đóng băng/mở băng, siêu tham số, bảng so sánh | `report/index.html`, `report/assets/` |
| Ảnh chụp TensorBoard | `output/` |
| Đồ thị loss và accuracy | `output/` |
| Checkpoint mô hình tốt nhất | `output/` |

## Tiêu chí nghiệm thu

* Mã nguồn chạy được từ đầu đến cuối, không lỗi.
* Nạp được ít nhất 2 mô hình pretrained và in được cấu trúc mô hình.
* Có thay lớp phân loại cuối và ghi rõ chiến lược đóng băng/mở băng.
* Có bảng so sánh ít nhất 3 cấu hình với learning rate và batch size khác nhau.
* Có log TensorBoard và ảnh chụp minh chứng.
* Báo cáo ghi rõ phiên bản thư viện và thiết bị huấn luyện.
* Không dùng tập test trong quá trình chọn mô hình.

## Câu hỏi thảo luận

1. Transfer learning khác fine-tuning ở điểm nào?
2. Vì sao cần thay lớp phân loại cuối khi dùng mô hình pretrained trên ImageNet?
3. Khi dữ liệu mới nhỏ, nên đóng băng nhiều lớp hay ít lớp? Vì sao?
4. Vì sao nên dùng learning rate nhỏ khi fine-tuning?
5. TensorBoard giúp phát hiện overfitting và vanishing gradient như thế nào?

## Tài liệu tham khảo

* TensorBoard tutorial: https://pytorch.org/tutorials/intermediate/tensorboard_tutorial.html
* torchvision models: https://pytorch.org/vision/stable/models.html
* CIFAR-10: https://www.cs.toronto.edu/~kriz/cifar.html
* [Đề bài chi tiết](description_lab_02.md)
* [Presentation](presentation_lab_02.md)

## Cấu trúc thư mục

```text
lab02/
├── README.md
├── description_lab_02.md
├── presentation_lab_02.md
├── transfer_finetune.ipynb
├── data/                 # CIFAR-10 (không đưa vào Git)
├── report/
│   ├── index.html
│   └── assets/
└── output/               # kết quả thực nghiệm (đưa vào Git)
```

## Trạng thái

Đề bài đã có. Notebook trống. Báo cáo là khung trang. Chưa có kết quả thực nghiệm.
