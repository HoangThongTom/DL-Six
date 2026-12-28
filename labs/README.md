# Quản lý bài lab

Thư mục này chứa đề bài của các bài thực hành môn Học Sâu. Repo chỉ ghi đề bài, không chứa mã nguồn và không chứa lời giải.

## Cấu trúc chuẩn của một lab

```text
labs/
└── lab0X/
    ├── README.md               # Tóm tắt lab: mục tiêu, nội dung, sản phẩm cần nộp
    ├── description_lab_0X.md   # Đề bài chi tiết: đề gốc, yêu cầu, sản phẩm, tiêu chí nghiệm thu
    ├── presentation_lab_0X.md  # Đề cương presentation của lab
    ├── report/                 # Báo cáo: index.html (trang báo cáo), assets/
    └── output/                 # Kết quả thực nghiệm (đưa vào Git)
```

Quy ước thư mục:

* `report/index.html`: trang báo cáo tĩnh của lab. Hiện chỉ là khung, chưa có kết quả. Không chứa mã nguồn của lab.
* `report/assets/`: hình ảnh và tài nguyên cho trang báo cáo.
* `output/`: nơi lưu kết quả chạy thực nghiệm (checkpoint, đồ thị, ảnh, bảng điểm). Nội dung trong `output/` được đưa vào Git.
* `data/`: dữ liệu của lab. Không đưa vào Git; dữ liệu được lưu trên Google Drive (xem mục "Dữ liệu đã tải về").

## Cấu trúc của một file `description_lab_0X.md`

1. **Thông tin chung:** lab số mấy, chương nào, Practice nào, chủ đề.
2. **Đề bài gốc:** nội dung Practice chép nguyên văn từ slide.
3. **Mục tiêu học tập:** sinh viên cần nắm được gì sau bài lab.
4. **Yêu cầu chi tiết:** dữ liệu, tiền xử lý, mô hình, huấn luyện, đánh giá, trực quan hóa.
5. **Sản phẩm cần nộp:** danh sách file và nội dung báo cáo.
6. **Tiêu chí nghiệm thu:** điều kiện để bài lab được đánh giá là đạt.
7. **Câu hỏi thảo luận:** câu hỏi dùng cho báo cáo và buổi trình bày.
8. **Tài liệu tham khảo:** link có trong slide hoặc tài liệu chính thức.
9. **Quan hệ tài liệu:** liên kết tới README và presentation của lab.

## Danh sách lab

* **Lab 01:** [Phân loại FashionMNIST với PyTorch](lab01/description_lab_01.md) — Chương 2, Practice 1.
* **Lab 02:** [Transfer learning và fine-tuning mô hình pretrained](lab02/description_lab_02.md) — Chương 3, Practice 2.
* **Lab 03:** [Hugging Face: sentiment analysis và fine-tuning](lab03/description_lab_03.md) — Chương 4, Practice 3.
* **Lab 04:** [CNN cho phân loại ảnh và object detection](lab04/description_lab_04.md) — Chương 5, Practice 5.
* **Lab 05:** [RNN, LSTM, GRU cho dữ liệu chuỗi](lab05/description_lab_05.md) — Chương 6, Practice.

## Nguyên tắc của repo

* Ghi đề bài, presentation và kết quả thực nghiệm. Không viết mã nguồn, không viết lời giải.
* Không thêm dữ liệu vào Git. Dữ liệu lưu trên Google Drive. Kết quả thực nghiệm trong `output/` được đưa vào Git.
* Đề bài gốc từ slide luôn được giữ nguyên văn và ghi rõ nguồn.
* Nếu đề trong slide không đầy đủ, ghi rõ phần nào là diễn giải.

## Dữ liệu đã tải về

Dữ liệu nằm trong `data/` của từng lab và không đưa vào Git (xem `.gitignore`). Dữ liệu được lưu trên Google Drive, thư mục [DL-Labs-Data](https://drive.google.com/drive/folders/1irF6Pcap5cLvpXSF5JY1lhP_LyZG4ySs) (mở bằng link, không cần đăng nhập). Tải file về rồi giải nén vào `data/` của lab tương ứng.

| Lab | Thư mục | Nội dung | Nguồn | Google Drive |
| --- | --- | --- | --- | --- |
| Lab 01 | `lab01/data/FashionMNIST/raw/` | 4 file `.gz` và 4 file idx đã giải nén (train/test images và labels) | `https://ossci-datasets.s3.amazonaws.com/mnist/` | [lab01-fashionmnist](https://drive.google.com/drive/folders/1Ewn5sdoIeIny7tRi2C3jv1JWIWeRrxcW) |
| Lab 02 | `lab02/data/` | `cifar-10-python.tar.gz` và thư mục đã giải nén `cifar-10-batches-py/` | `https://data.brainchip.com/dataset-mirror/cifar10/cifar-10-python.tar.gz` | [lab02-cifar10](https://drive.google.com/drive/folders/1bLUMefmOvQzrlfaS0otV9HQvYjZhjrhQ) (file nén) |
| Lab 03 | `lab03/data/imdb/` | `train`, `test`, `unsupervised` (file parquet của Hugging Face) | `https://huggingface.co/datasets/stanfordnlp/imdb` | [lab03-imdb](https://drive.google.com/drive/folders/1hxAlW6DrKHhHkTzwohY2zYgMO7OhxLir) |
| Lab 04 | `lab04/data/coco128/` | 128 ảnh và 128 file nhãn YOLO (chỉ là bộ mẫu; thay bằng bộ dữ liệu lớp quy định nếu có) | `https://github.com/ultralytics/assets/releases/download/v0.0.0/coco128.zip` | [lab04-coco128](https://drive.google.com/drive/folders/1kgCSp3dHT9P8W5Focj-ST3IYCGmgcZs2) |
| Lab 05 | `lab05/data/tinyshakespeare/input.txt` | Văn bản mẫu cho sinh văn bản theo ký tự (40.000 dòng) | `https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt` | [lab05-tinyshakespeare](https://drive.google.com/drive/folders/1_ZpLqNT_GBLywKVERfatIqLoquX0in61) |
