# Quản lý bài lab

Thư mục này chứa 5 bài thực hành của môn Học Sâu. Mỗi lab có cùng một bố cục để dễ tìm file và dễ chấm bài.

Repo chỉ ghi đề bài, đề cương presentation và chỗ lưu kết quả. Repo không chứa mã nguồn giải và không chứa lời giải.

## Mục lục

* [Cấu trúc chuẩn của một lab](#cấu-trúc-chuẩn-của-một-lab)
* [Ý nghĩa từng file](#ý-nghĩa-từng-file)
* [Cấu trúc của `description_lab_0X.md`](#cấu-trúc-của-description_lab_0xmd)
* [Cấu trúc của `presentation_lab_0X.md`](#cấu-trúc-của-presentation_lab_0xmd)
* [Quy trình làm một lab](#quy-trình-làm-một-lab)
* [Danh sách lab](#danh-sách-lab)
* [Dữ liệu đã tải về](#dữ-liệu-đã-tải-về)
* [Nguyên tắc của repo](#nguyên-tắc-của-repo)
* [Trạng thái](#trạng-thái)

## Cấu trúc chuẩn của một lab

```text
labs/
└── lab0X/
    ├── README.md               # Tóm tắt lab: mục tiêu, yêu cầu, sản phẩm, tiêu chí
    ├── description_lab_0X.md   # Đề bài chi tiết: đề gốc, yêu cầu, sản phẩm, nghiệm thu
    ├── presentation_lab_0X.md  # Đề cương presentation theo slide
    ├── <ten_lab>.ipynb         # Notebook trống, có ghi chú, chưa có mã nguồn
    ├── data/                   # Dữ liệu của lab (bỏ qua bởi Git)
    ├── report/
    │   ├── index.html          # Trang báo cáo tĩnh
    │   └── assets/             # Hình ảnh và tài nguyên cho trang báo cáo
    └── output/                 # Kết quả thực nghiệm (đưa vào Git)
```

## Ý nghĩa từng file

| File / thư mục | Nội dung | Có trong Git |
| --- | --- | --- |
| `README.md` | Tóm tắt lab: thông tin chung, mục tiêu, các bước làm, sản phẩm, tiêu chí, tài liệu | Có |
| `description_lab_0X.md` | Đề bài đầy đủ: đề gốc từ slide, yêu cầu chi tiết từng phần, sản phẩm, tiêu chí nghiệm thu, câu hỏi thảo luận | Có |
| `presentation_lab_0X.md` | Đề cương trình bày: bảng slide, nội dung, minh họa, thời lượng | Có |
| `*.ipynb` | Notebook trống của lab. Chỉ có ghi chú và tiêu đề phần, không có mã nguồn | Có |
| `data/` | Dữ liệu đã tải của lab | Không (xem mục Dữ liệu) |
| `report/index.html` | Trang báo cáo tĩnh, không dùng JavaScript, mở trực tiếp bằng trình duyệt | Có |
| `report/assets/` | Hình, biểu đồ, ảnh chụp dùng trong trang báo cáo | Có |
| `output/` | Kết quả chạy thực nghiệm: checkpoint, đồ thị, ảnh, bảng điểm | Có |

Quy ước thư mục:

* `report/index.html` hiện là khung trang, chưa có kết quả. Không đặt mã nguồn của lab ở đây.
* `output/` chỉ chứa kết quả do sinh viên chạy ra. Không đặt file tạm, không đặt dữ liệu.
* `data/` giữ nguyên cấu trúc thư mục của bộ dữ liệu gốc để notebook nạp đúng đường dẫn.

## Cấu trúc của `description_lab_0X.md`

1. **Thông tin chung:** lab số mấy, chương nào, Practice nào, bài toán, dữ liệu, công cụ, hình thức.
2. **Đề bài gốc:** nội dung trang Practice, chép nguyên văn từ slide.
3. **Mục tiêu học tập:** sinh viên cần nắm được gì sau bài lab.
4. **Yêu cầu chi tiết:** dữ liệu, tiền xử lý, mô hình, huấn luyện, đánh giá, trực quan hóa.
5. **Sản phẩm cần nộp:** danh sách file và nội dung báo cáo.
6. **Tiêu chí nghiệm thu:** điều kiện để bài lab được đánh giá là đạt.
7. **Câu hỏi thảo luận:** câu hỏi dùng cho báo cáo và buổi trình bày.
8. **Tài liệu tham khảo:** link có trong slide hoặc tài liệu chính thức.
9. **Quan hệ tài liệu:** liên kết tới README và presentation của lab.

## Cấu trúc của `presentation_lab_0X.md`

1. Bảng slide: số slide, nội dung cần nói, minh họa gợi ý.
2. Kiến thức nền lấy từ chương tương ứng.
3. Đề bài và phạm vi thực hiện.
4. Dữ liệu và cách xử lý.
5. Quy trình dự kiến và kế hoạch đánh giá.
6. Sản phẩm bàn giao và phân công.
7. Câu hỏi dự kiến và tài liệu tham khảo.

Thời lượng gợi ý: 10-15 phút trình bày, 5 phút hỏi đáp.

## Quy trình làm một lab

1. Đọc `README.md` của lab để nắm mục tiêu và sản phẩm.
2. Đọc `description_lab_0X.md` để nắm đủ yêu cầu và tiêu chí nghiệm thu.
3. Tải dữ liệu từ Google Drive, giải nén vào `data/` của lab.
4. Mở notebook của lab, làm từng phần theo yêu cầu.
5. Lưu kết quả vào `output/`: checkpoint, đồ thị loss, ảnh dự đoán, bảng so sánh.
6. Cập nhật `report/index.html` và `report/assets/` khi có kết quả thật.
7. Đối chiếu lại với mục "Tiêu chí nghiệm thu" trong description trước khi nộp.
8. Chuẩn bị presentation theo `presentation_lab_0X.md`.

## Danh sách lab

| Lab | Chủ đề | Chương / Practice | Notebook | README |
| --- | --- | --- | --- | --- |
| Lab 01 | Phân loại FashionMNIST với PyTorch | Chương 2 — Practice 1 | `fashionmnist_pytorch.ipynb` | [lab01/README.md](lab01/README.md) |
| Lab 02 | Transfer learning và fine-tuning mô hình pretrained | Chương 3 — Practice 2 | `transfer_finetune.ipynb` | [lab02/README.md](lab02/README.md) |
| Lab 03 | Hugging Face: sentiment analysis và fine-tuning | Chương 4 — Practice 3 | `huggingface_sentiment.ipynb` | [lab03/README.md](lab03/README.md) |
| Lab 04 | CNN cho phân loại ảnh và object detection | Chương 5 — Practice 5 | `cnn_object_detection.ipynb` | [lab04/README.md](lab04/README.md) |
| Lab 05 | RNN, LSTM, GRU cho dữ liệu chuỗi | Chương 6 — Practice | `rnn_sequence.ipynb` | [lab05/README.md](lab05/README.md) |

## Dữ liệu đã tải về

Dữ liệu nằm trong `data/` của từng lab và không đưa vào Git (xem `.gitignore`). Dữ liệu được lưu trên Google Drive, thư mục [DL-Labs-Data](https://drive.google.com/drive/folders/1irF6Pcap5cLvpXSF5JY1lhP_LyZG4ySs) (mở bằng link, không cần đăng nhập). Tải file về rồi giải nén vào `data/` của lab tương ứng.

| Lab | Thư mục | Nội dung | Nguồn | Google Drive |
| --- | --- | --- | --- | --- |
| Lab 01 | `lab01/data/FashionMNIST/raw/` | 4 file `.gz` và 4 file idx đã giải nén (train/test images và labels) | `https://ossci-datasets.s3.amazonaws.com/mnist/` | [lab01-fashionmnist](https://drive.google.com/drive/folders/1Ewn5sdoIeIny7tRi2C3jv1JWIWeRrxcW) |
| Lab 02 | `lab02/data/` | `cifar-10-python.tar.gz` và thư mục đã giải nén `cifar-10-batches-py/` | `https://data.brainchip.com/dataset-mirror/cifar10/cifar-10-python.tar.gz` | [lab02-cifar10](https://drive.google.com/drive/folders/1bLUMefmOvQzrlfaS0otV9HQvYjZhjrhQ) (file nén) |
| Lab 03 | `lab03/data/imdb/` | `train`, `test`, `unsupervised` (file parquet của Hugging Face) | `https://huggingface.co/datasets/stanfordnlp/imdb` | [lab03-imdb](https://drive.google.com/drive/folders/1hxAlW6DrKHhHkTzwohY2zYgMO7OhxLir) |
| Lab 04 | `lab04/data/coco128/` | 128 ảnh và 128 file nhãn YOLO (chỉ là bộ mẫu; thay bằng bộ dữ liệu lớp quy định nếu có) | `https://github.com/ultralytics/assets/releases/download/v0.0.0/coco128.zip` | [lab04-coco128](https://drive.google.com/drive/folders/1kgCSp3dHT9P8W5Focj-ST3IYCGmgcZs2) |
| Lab 05 | `lab05/data/tinyshakespeare/input.txt` | Văn bản mẫu cho sinh văn bản theo ký tự (40.000 dòng) | `https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt` | [lab05-tinyshakespeare](https://drive.google.com/drive/folders/1_ZpLqNT_GBLywKVERfatIqLoquX0in61) |

Cách giải nén:

* Lab 01: giữ nguyên 4 file `.gz` trong `lab01/data/FashionMNIST/raw/`. `torchvision` đọc trực tiếp hoặc giải nén tại chỗ.
* Lab 02: giải nén `cifar-10-python.tar.gz` vào `lab02/data/` để có thư mục `cifar-10-batches-py/`.
* Lab 03: đặt 3 file parquet vào `lab03/data/imdb/`, giữ nguyên tên file.
* Lab 04: giải nén `coco128.zip` vào `lab04/data/` để có thư mục `coco128/` gồm `images/` và `labels/`.
* Lab 05: đặt `input.txt` vào `lab05/data/tinyshakespeare/`.

## Nguyên tắc của repo

* Ghi đề bài, presentation và kết quả thực nghiệm. Không viết mã nguồn, không viết lời giải.
* Không thêm dữ liệu vào Git. Dữ liệu lưu trên Google Drive. Kết quả thực nghiệm trong `output/` được đưa vào Git.
* Đề bài gốc từ slide luôn được giữ nguyên văn và ghi rõ nguồn.
* Nếu đề trong slide không đầy đủ, ghi rõ phần nào là diễn giải.
* Chỉ ghi kết quả sau khi chạy thật. Không điền số liệu ước lượng.
* Tập test chỉ dùng để đánh giá lần cuối.

## Trạng thái

| Lab | Đề bài | Presentation | Notebook | Dữ liệu | Kết quả (`output/`) |
| --- | --- | --- | --- | --- | --- |
| Lab 01 | Có | Có | Trống | Đã tải | Chưa có |
| Lab 02 | Có | Có | Trống | Đã tải | Chưa có |
| Lab 03 | Có | Có | Trống | Đã tải | Chưa có |
| Lab 04 | Có | Có | Trống | Đã tải | Chưa có |
| Lab 05 | Có | Có | Trống | Đã tải | Chưa có |
