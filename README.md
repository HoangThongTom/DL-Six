# Deep Learning Labs

Repo này ghi lại toàn bộ bài thực hành (lab) của môn Học Sâu: đề bài, đề cương presentation, khung báo cáo và nơi lưu kết quả thực nghiệm. Nội dung bám theo bộ slide trong thư mục `Tài liệu DL`.

Repo **không có mã nguồn giải và không có lời giải**. Mỗi lab chỉ nêu yêu cầu, sản phẩm cần nộp và tiêu chí nghiệm thu. Kết quả thực nghiệm do sinh viên tự chạy rồi đặt vào `output/` của lab.

## Mục lục

* [Phạm vi repo](#phạm-vi-repo)
* [Nguồn tài liệu](#nguồn-tài-liệu)
* [Cấu trúc thư mục](#cấu-trúc-thư-mục)
* [Danh sách lab](#danh-sách-lab)
* [Dữ liệu](#dữ-liệu)
* [Quy ước chung](#quy-ước-chung)
* [Cách dùng repo](#cách-dùng-repo)
* [Trạng thái](#trạng-thái)

## Phạm vi repo

Repo có:

* Đề bài chi tiết của 5 lab, chép nguyên văn phần Practice trong slide và ghi rõ nguồn.
* Đề cương presentation cho từng lab và một topic riêng về VLM (CLIP).
* Khung báo cáo dạng trang tĩnh (`report/index.html`) cho từng lab.
* Thư mục `output/` để chứa kết quả thực nghiệm; nội dung trong đây được đưa vào Git.
* Notebook trống (chỉ có ghi chú) để sinh viên tự điền mã nguồn.

Repo không có:

* Mã nguồn giải, lời giải, đáp án.
* Kết quả giả hoặc số liệu chưa chạy.
* Dữ liệu trong Git. Dữ liệu nằm trên Google Drive, xem mục [Dữ liệu](#dữ-liệu).

## Nguồn tài liệu

| Chương | File trong `Tài liệu DL` | Nội dung chính | Lab dùng |
| --- | --- | --- | --- |
| Chương 1 | `Chapter1. INTRODUCTION TO DEEP LEARNING.pdf` | Khái niệm, lịch sử, ứng dụng, bài toán chính, dataset | Không có Practice |
| Chương 2 | `Chapter 2 - ARTIFICIAL NEURAL NETWORKS.pdf` | ANN, MLP, lan truyền xuôi/ngược, hàm mất mát, hàm kích hoạt, quy trình PyTorch | Lab 01 |
| Chương 3 | `Chapter 3 - TRAINING DEEP NEURAL NETWORKS (1)-2.pdf` | Vòng huấn luyện PyTorch, validation, TensorBoard, gradient, regularization, transfer learning | Lab 02 |
| Chương 4 | `Chapter 4 - FINE-TUNE MODELS AND TRAINING ALGORITHMS-3.pdf` | Fine-tuning, optimizer, learning rate scheduler, gradient clipping, Hugging Face | Lab 03 |
| Chương 5 (phần 1) | `Chapter 5 - CNNs_Part1.pdf` | CNN: lớp tích chập, pooling, kiến trúc CNN nổi tiếng | Lab 04 |
| Chương 5 (phần 2) | `Chapter 5 - CNNs (part2) - Object_Detection_Survey.pptx.pdf` | Khảo sát object detection, anchor, label assignment | Lab 04 |
| Chương 6 | `Chapter 6 - RNNs.pdf` | RNN, LSTM, GRU, bidirectional RNN, encoder-decoder | Lab 05 |

Bảng đối chiếu Chương → Practice → Lab nằm trong [`docs/README.md`](docs/README.md).

## Cấu trúc thư mục

```text
DL-Labs/
├── README.md                 # Giới thiệu repo, nguồn, bảng lab, dữ liệu, quy ước
├── .gitignore                # Bỏ qua data/ và file tạm; giữ output/
├── docs/
│   └── README.md             # Bảng đối chiếu Chương -> Practice -> Lab
├── labs/
│   ├── README.md             # Quản lý lab, cấu trúc chuẩn, bảng dữ liệu
│   ├── lab01/
│   │   ├── README.md                     # Tóm tắt lab (file này)
│   │   ├── description_lab_01.md         # Đề bài chi tiết
│   │   ├── presentation_lab_01.md        # Đề cương presentation
│   │   ├── fashionmnist_pytorch.ipynb    # Notebook trống của lab
│   │   ├── data/                         # Dữ liệu (bỏ qua bởi Git)
│   │   ├── report/                       # Báo cáo: index.html, assets/
│   │   └── output/                       # Kết quả thực nghiệm (đưa vào Git)
│   ├── lab02/  (transfer_finetune.ipynb)
│   ├── lab03/  (huggingface_sentiment.ipynb)
│   ├── lab04/  (cnn_object_detection.ipynb)
│   └── lab05/  (rnn_sequence.ipynb)
└── presentations/
    ├── README.md             # Hướng dẫn dùng đề cương presentation
    └── presentation_topic_vlm_clip.md   # Đề cương topic VLM (CLIP)
```

Mỗi lab có cùng một bố cục: `README.md`, `description_lab_0X.md`, `presentation_lab_0X.md`, một notebook, `data/`, `report/`, `output/`.

## Danh sách lab

| Lab | Chủ đề | Chương / Practice | Notebook | Dữ liệu | Đề bài | Presentation |
| --- | --- | --- | --- | --- | --- | --- |
| [Lab 01](labs/lab01/README.md) | Phân loại FashionMNIST với PyTorch | Chương 2 — Practice 1 | `fashionmnist_pytorch.ipynb` | FashionMNIST | [description](labs/lab01/description_lab_01.md) | [presentation](labs/lab01/presentation_lab_01.md) |
| [Lab 02](labs/lab02/README.md) | Transfer learning và fine-tuning | Chương 3 — Practice 2 | `transfer_finetune.ipynb` | CIFAR-10 | [description](labs/lab02/description_lab_02.md) | [presentation](labs/lab02/presentation_lab_02.md) |
| [Lab 03](labs/lab03/README.md) | Hugging Face: sentiment và fine-tuning | Chương 4 — Practice 3 | `huggingface_sentiment.ipynb` | IMDb (parquet) | [description](labs/lab03/description_lab_03.md) | [presentation](labs/lab03/presentation_lab_03.md) |
| [Lab 04](labs/lab04/README.md) | CNN và object detection | Chương 5 — Practice 5 | `cnn_object_detection.ipynb` | CIFAR-10, COCO128 (mẫu) | [description](labs/lab04/description_lab_04.md) | [presentation](labs/lab04/presentation_lab_04.md) |
| [Lab 05](labs/lab05/README.md) | RNN, LSTM, GRU cho dữ liệu chuỗi | Chương 6 — Practice | `rnn_sequence.ipynb` | Tiny Shakespeare | [description](labs/lab05/description_lab_05.md) | [presentation](labs/lab05/presentation_lab_05.md) |

Chương 1 không có trang Practice trong slide. Kiến thức Chương 1 dùng làm phần mở đầu cho presentation của các lab.

Topic riêng: [VLM — CLIP và đối sánh ảnh – văn bản](presentations/presentation_topic_vlm_clip.md).

## Dữ liệu

Dữ liệu không nằm trong Git. Dữ liệu nằm trên Google Drive, thư mục [DL-Labs-Data](https://drive.google.com/drive/folders/1irF6Pcap5cLvpXSF5JY1lhP_LyZG4ySs). Mở bằng link, không cần đăng nhập.

| Lab | Thư mục đích | Nội dung | Dung lượng | Google Drive |
| --- | --- | --- | --- | --- |
| Lab 01 | `lab01/data/FashionMNIST/raw/` | 4 file `.gz` của FashionMNIST | ~12 MB | [lab01-fashionmnist](https://drive.google.com/drive/folders/1Ewn5sdoIeIny7tRi2C3jv1JWIWeRrxcW) |
| Lab 02 | `lab02/data/` | `cifar-10-python.tar.gz` (giải nén ra `cifar-10-batches-py/`) | ~170 MB | [lab02-cifar10](https://drive.google.com/drive/folders/1bLUMefmOvQzrlfaS0otV9HQvYjZhjrhQ) |
| Lab 03 | `lab03/data/imdb/` | 3 file parquet: train, test, unsupervised | ~83 MB | [lab03-imdb](https://drive.google.com/drive/folders/1hxAlW6DrKHhHkTzwohY2zYgMO7OhxLir) |
| Lab 04 | `lab04/data/` | `coco128.zip` (bộ mẫu object detection) | ~7 MB | [lab04-coco128](https://drive.google.com/drive/folders/1kgCSp3dHT9P8W5Focj-ST3IYCGmgcZs2) |
| Lab 05 | `lab05/data/tinyshakespeare/` | `input.txt` cho sinh văn bản theo ký tự | ~1,1 MB | [lab05-tinyshakespeare](https://drive.google.com/drive/folders/1_ZpLqNT_GBLywKVERfatIqLoquX0in61) |

Tải file về rồi giải nén vào thư mục `data/` của lab tương ứng. Bảng nguồn gốc và cách giải nén nằm trong [`labs/README.md`](labs/README.md#dữ-liệu-đã-tải-về).

## Quy ước chung

* **Ngôn ngữ:** đề bài, báo cáo và presentation viết bằng tiếng Việt. Tên biến, tên thư viện và thuật ngữ giữ nguyên tiếng Anh.
* **Đề bài gốc:** phần Practice chép nguyên văn từ slide, có ghi số chương và số trang. Nếu slide thiếu chi tiết, phần diễn giải được ghi rõ là diễn giải.
* **Không có lời giải:** repo không chứa mã nguồn giải. Notebook chỉ có ghi chú và chỗ trống để điền.
* **Kết quả thật:** chỉ ghi kết quả sau khi chạy thật. Không điền số liệu ước lượng.
* **Tập test:** chỉ dùng để đánh giá lần cuối, không dùng để chọn mô hình hay siêu tham số.
* **Đặt tên file:** dùng chữ thường, có số lab, không dấu cách.

## Cách dùng repo

1. Clone repo:

   ```bash
   git clone https://github.com/HoangThongTom/DL-Six.git
   ```

2. Mở README của lab cần làm trong `labs/lab0X/README.md`.
3. Đọc `description_lab_0X.md` để nắm đầy đủ yêu cầu.
4. Tải dữ liệu từ Google Drive, giải nén vào `labs/lab0X/data/`.
5. Làm bài trong notebook của lab.
6. Đặt kết quả (đồ thị, ảnh, bảng, checkpoint) vào `labs/lab0X/output/`.
7. Cập nhật `labs/lab0X/report/index.html` và `report/assets/` khi có kết quả.

## Trạng thái

| Hạng mục | Trạng thái |
| --- | --- |
| Đề bài 5 lab | Đã có |
| Đề cương presentation 5 lab | Đã có |
| Đề cương topic VLM (CLIP) | Đã có |
| Notebook 5 lab | Có file, chưa có mã nguồn |
| Báo cáo (`report/index.html`) | Khung trang, chưa có kết quả |
| Kết quả thực nghiệm (`output/`) | Chưa có |
| Dữ liệu | Đã tải, lưu trên Google Drive |

Khi có kết quả, cập nhật bảng này và bảng trạng thái trong [`labs/README.md`](labs/README.md).
